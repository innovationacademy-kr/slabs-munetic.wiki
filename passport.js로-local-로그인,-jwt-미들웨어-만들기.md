> 작성일/작성자 : 2022-01-10 / chaepark

## 💡 Passport.js란?
Passport.js는 express 기반 서버에서 사용할 수 있는 인증/인가 미들웨어 모듈입니다. 제공하고 있는 함수들이 매우 추상화되어있는데 비해 공식문서가 친절한 편이 아니라 처음 접하는 분들에게는 다소 이해하기 어려울 수 있어 이 문서를 남깁니다.

## 💡 Passport.js 사용 이유
Passport 활용법만 알고 있으면 인증/인가 로직을 간편하게 구현할 수 있다는 장점이 있습니다. 코드량도 줄일 수 있습니다. 또한 지원하고 있는 OAUTH strategy가 많아 매우 편리합니다. 42서버 OAUTH도 지원합니다.

프로젝트 1팀은 다음의 모듈을 사용하였습니다.
- passport
- passport-local
- passport-jwt

프로젝트 1팀이 패스포트로 구현한 인증 로직 종류는 다음과 같습니다.
- local 로그인 
- jwt accessToken으로 인가 확인
- jwt refreshToken으로 accessToken 갱신

인증/인가 api가 앱/어드민이 구분되어있기 때문에 각 3개, 총 6개의 인증 관련 패스포트 로직이 개발되어있습니다.

## 💡 Passport.js로 local 로그인 구현하기

### 0️⃣ 패스포트 init
app.ts에 passport를 init해줍니다.
```ts
import passport from 'passport';
app.use(passport.initialize());
```

### 1️⃣ Strategy 인스턴스 생성
passport에서는 Strategy라는 개념을 사용합니다. local strategy 인스턴스는 두개의 인자를 받습니다. 첫번째는 사용자가 로그인을 위해 입력한 데이터이며 두번째는 인증 로직이 담긴 콜백함수입니다.
```ts
import passportLocal from 'passport-local';
const Strategy = passportLocal.Strategy;

const LocalStrategy = () =>
  new Strategy(
    //로그인시 login_id, login_password 데이터를 사용함을 명시합니다.
    { usernameField: 'login_id', passwordField: 'login_password' },
    //위에서 정의된 데이터를 받아 실행할 콜백함수입니다.
    localStrategyCallback,
  );
```
local Strategy에 담긴 콜백함수는 다음과 같습니다. strategy 콜백 함수는 3가지 인자를 갖습니다. 마지막 인자인 done은 passport 모듈에서 제공하는 콜백함수입니다. done 함수는 인증 strategy 콜백 함수 다음에 수행되는 controller함수에 인증 결과를 전달합니다. 추상화되어있는 함수기 때문에 모듈을 뜯어보지 않는이상 내부적으로 어떤 동작을 하는지 확인할 수 없습니다. 
```ts
const localStrategyCallback = async (
  login_id: string,
  login_password: string,
  done: any,
) => {
  //login_id를 기준으로 해당하는 유저가 존재하는지 db조회를 수행합니다.
  const [user] = await UserService.searchActiveUser({ login_id });
  if (
    !user || // 해당 유저가 존재하는지
    (user.type !== 'Tutor' && user.type !== 'Student') || // Admin 계정이 유입되진 않았는지
    user.deletedAt !== null //삭제된 계정인지
  )
    return done(null, false, {
      message: '입력하신 id에 해당하는 계정이 없습니다.',
    });
  //login_id가 존재한다면 비밀번호가 올바른지 확인합니다. db에 저장된 비밀번호는 bcrypt로 암호화 되어있습니다.
  const encryptedPassword = (await user?.toJSON().login_password) as string;
  if (!(await verifyPassword(login_password, encryptedPassword)))
    return done(null, false, { message: '잘못된 비밀번호 입니다.' });

  return done(null, user.toJSON()); //아이디와 비밀번호 모두 올바르면 다음 컨트롤러 함수에 조회한 유저 정보를 넘겨줍니다.
};

export default LocalStrategy
```
### 2️⃣ strategy 함수 호출
라우터에서 인증관련 요청이 들어왔을 때 사용할 strategy를 미들웨어로 호출합니다. 'local'이라는 이름을 함께 부여합니다. passport.authenticate('local')을 선언하면 해당 이름과 매칭되어있는 LocalStrategy()가 호출되는 방식입니다.
```
// routes/index.ts

passport.use('local', LocalStrategy()); 
```

### 3️⃣ 컨트롤러 생성
strategy 콜백함수에서 전달받은 데이터를 바탕으로 클라이언트에 응답할 컨트롤러 함수를 생성합니다. 위에서 설명한대로 passport.authenticate('local') 을 명시해 LocalStrategy 함수를 실행시킵니다. 이후 LocalStrategy함수 실행 결과(done함수에 담은 결과)가 passport.authenticate 두번째 인자로 주어진 콜백함수에 전달됩니다.
```ts
//auth.controller.ts
export const login: RequestHandler = (req, res, next) => {
  try {
    passport.authenticate('local', async (err, user, info) => {
      if (!user) //done에서 넘어온 두번쨰 함수를 기준으로 user가 존재하는지 아닌지를 판단
        return next(new ErrorResponse(Status.UNAUTHORIZED, info.message)); // user가 없으면 done함수에서 전달한 메세지를 에러 메세지로 등록해 응답
      const accessToken = await jwt.accessToken(user);
      const { token, cookieOptions } = await jwt.refreshToken(user);
      res.cookie('refreshToken', token, cookieOptions);
      res.status(Status.OK).json(new ResJSON('request success', accessToken));
    })(req, res, next);
  } catch (err) {
    next(err);
  }
};
```
### 

## 💡 Passport.js로 jwt 인가 미들웨어 구현하기
