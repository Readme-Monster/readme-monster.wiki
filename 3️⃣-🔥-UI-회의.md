### 고민

- open ai 사용하려면 user api key   있어야 하는데 그럼 회원가입할때 api key를 받아와야함
- auto 카테고리는 api key가 필요하기 때문에 로그인한 회원만 사용가능하도록 제한 해야할듯?
- auto 카테고리에서 자동생성을 여러번 하고 싶다면?
    - create 버튼을 클릭하면 리스트 형식으로 쌓인다.
    - ( + )버튼을 추가해서 모달식으로 바꾼다.
- 반응형 desktop/table

### 로고

- https://www.iconfinder.com/

### gnb

- 로그인 안됐을 경우 → 로그인버튼
- 로그인 됐을 경우 → 프로필 아이콘
    - hover 일 경우 아래에 마이페이지 tooltip

### 로그인

- 로그인 완료시 editor 페이지로 이동
- 이름 / 전화번호 이메일 비밀번호
- 전화번호 인증
    - https://firebase.google.com/docs/auth/web/phone-auth?hl=ko
- 소셜로그인
    - 카카오

### 마이페이지

- 접근시 비밀번호 입력하고 페이지 접속 가능
- 수정 안되고 탈퇴 기능만

### 404 페이지

- 404

### task 분배

- 지홍
    - 로그인
    - 회원가입
    - 홈
        - router 세팅
        
        [React Router Testing](https://frontend.turing.edu/lessons/module-3/react-router-testing.html)
        
        - react-router test 하는법
        
        [Testing React Router apps with Jest and Enzyme](https://medium.com/@antonybudianto/react-router-testing-with-jest-and-enzyme-17294fefd303)
        
- 용현
    - 공통컴포넌트
    - 404페이지
    - 로딩스피너
- 재협
    - 에디터페이지
- 규성
    - 마이페이지
    - 템플릿 리스트