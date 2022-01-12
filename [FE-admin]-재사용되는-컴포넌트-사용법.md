> 작성일/작성자 : 2022-01-12 / chaepark <br>
다음의 글에 오류나 잘못된 정보가 있다면 알려주시고 정정 부탁드립니다.

## 💡 Inputs
어드민 페이지와 비밀번호 변경 페이지에서 사용되고 있는 input 컴포넌트 들입니다. 재사용 및 props를 사용한 제한적인 커스터마이징이 가능합니다. 커스터마이징 가능한 부분들은 props로 값을 지정해주어야 합니다. 사용 예는 다음과 같습니다.

### Inputs/CustomInput
<img width="217" alt="스크린샷 2022-01-12 오후 7 30 55" src="https://user-images.githubusercontent.com/50102773/149124064-c1c8b9c2-9284-41da-bee6-c9dda235644f.png">
<img width="216" alt="스크린샷 2022-01-12 오후 7 35 50" src="https://user-images.githubusercontent.com/50102773/149124277-74901448-8fcb-452c-b6fd-65580fdc3fa1.png">

```ts
import CustomInput from '../'

const [email, setEmail] = useState('');
<CustomInput
   width="20rem" //input width값
   text="Email" //input 상단 텍스트
   fontSize="1.5rem" // font-size값
   name="Email" // label for, input id 값
   value={email} // input-value 값, 보통 state 변수
   onChangeEvent={e => { //changeEvent
     setEmail(e.target.value);
     setButtonText('중복');
   }}
   error={buttonText === '❌'} // input value가 invalid한 경우 true, valid한 경우 false
/>
```

### Inputs/CustomPasswordInputs
<img width="183" alt="스크린샷 2022-01-12 오후 7 36 57" src="https://user-images.githubusercontent.com/50102773/149124477-5fae1f52-a398-46c6-a9c3-6d7d049bf1af.png">

```ts
import CustomPasswordInput from '../'

const [password, setPassword] = useState('');
const [showPassword, setShowPassword] = useState(false)
<CustomPasswordInput
  width="15rem" // input width 값
  fontSize="1.5rem" // input font-size 값
  showPassword={showPassword} // boolean
  clickEvent={() => setShowPassword(!showPassword)} // password 텍스트로 보여줄지에 대한 이벤트
  value={password} // input value값
  onChangeEvent={e => setPassword(e.target.value)} //onChange event
/>
```

### Inputs/CustomSelect
<img width="179" alt="스크린샷 2022-01-12 오후 7 37 25" src="https://user-images.githubusercontent.com/50102773/149124562-85ac42f1-3118-40c9-ab4c-bfc830d85c15.png">

```ts
import CustomPasswordInput from '../'

const [auth, setAuth] = useState('Admin');
<CustomSelect
  width="15rem" //width값
  fontSize="1.5rem" //font-size값
  value={auth} // value값
  items={['Admin', 'Owner']} // 리스트에 들어갈 요소들
  onChangeEvent={(e: SelectChangeEvent) => //changeEvent
    setAuth(e.target.value)
  }
/>
```

## 💡 Table
유저, 어드민유저, 레슨 페이지에서 재사용되고 있는 Table 사용법입니다. 페이지 별 필요한 테이블 컬럼이 다르기 때문에 페이지 주소에 따라 헤드와 로우 컬럼값을 교체해 사용하고 있습니다.

<img width="600" alt="스크린샷 2022-01-12 오후 8 16 47" src="https://user-images.githubusercontent.com/50102773/149130412-3b0f9a5d-363b-4c50-a95f-c2eeb78de808.png">



### Table/MUITable.ts
테이블 최상위 컴포넌트입니다. 테이블 모든 요소를 감싸고 있는 컨테이너 컴포넌트 입니다. MUITable을 사용하기 위해서는 다음의 props가 필요합니다. 

```ts
export type TableProps = {
  page: number; // 현재 페이지 number, 첫번째 페이지는 0부터 시작합니다.
  count: number; // 총 row(데이터)의 수
  rows: []; // 로우 정보들이 담긴 리스트
  rowsPerPage: number; // 한 페이지에 노출되는 row의 수
  handleChangePage: (
    event: React.MouseEvent<HTMLButtonElement> | null,
    newPage: number,
  ) => void; // 페이지 전환 이벤트
  handleChangeRowsPerPage: (event:  React.ChangeEvent<HTMLInputElement>) => void; // 한 페이지에 보여줄 row 수 변경 이벤트
};
```
사용예는 다음과 같습니다. 
```ts
export default function LessonListPage() {
  const [page, setPage] = useState<number>(0);
  const [rowsPerPage, setRowsPerPage] = useState<number>(10);
  const [rows, setRows] = useState<[]>([]);
  const [count, setCount] = useState(0);

  /**
   * Page 전환
   */
  const handleChangePage = (
    event: React.MouseEvent<HTMLButtonElement> | null,
    newPage: number,
  ) => {
    setPage(newPage);
  };

  /**
   * 한 페이지에 노출하는 row수
   */
  const handleChangeRowsPerPage = (
    event: React.ChangeEvent<HTMLInputElement>,
  ) => {
    setRowsPerPage(parseInt(event.target.value, 10));
    setPage(0);
  };

  useEffect(() => {
    const limit = 10;
    const offset = page * limit;
    Api.getAllLessons(offset, limit).then(({ data }: any) => {
      setRows(data.data.rows);
      setCount(parseInt(data.data.count, 10));
    });
  }, [page]);

  return (
    <MUITable
      page={page}
      count={count}
      rows={rows}
      rowsPerPage={rowsPerPage}
      handleChangePage={handleChangePage}
      handleChangeRowsPerPage={handleChangeRowsPerPage}
    />
  );
}

```



## 💡 grid
### Info/InfoGird
<img width="600" alt="스크린샷 2022-01-12 오후 8 15 10" src="https://user-images.githubusercontent.com/50102773/149130133-ed3486f5-6bdb-4682-af89-cd88807f7126.png">

