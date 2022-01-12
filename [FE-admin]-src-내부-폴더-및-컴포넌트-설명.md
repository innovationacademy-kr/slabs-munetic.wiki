## 🗂 src 폴더 구조

```bash
├─ src
│  ├─ components
│  ├─ contexts
│  ├─ lib
│  ├─ pages
│  ├─ style
│  ├─ types
│  ├─ App.ts
│  └─ main.ts
```
- components : 컴포넌트 폴더
- contexts : 전역 상태 관리 폴더
- lib : api 관리 폴더
- page : 라우팅 페이지 관련 폴더
- style : 전역 스타일 폴더
- types : 타입 관련 폴더

## 🗂 components 폴더 설명

```bash
├─ components
│  ├─ AdminUser
│  ├─ Auth
│  ├─ Info
│  │  ├─ Common
│  │  └─ Info
│  ├─ Inputs
│  ├─ style
│  ├─ Menu
│  ├─ Table
│  └─ Routing.tss
```
- AdminUser : `/admin_users`에서 admin 유저를 새로 추가하는 컴포넌트를 담고 있다.
- Auth : 로그인 페이지 로그인 input 컴포너트와 `/auth/password` 비밀번호 변경 컴포넌트를 담고 있다.
- Info : ``