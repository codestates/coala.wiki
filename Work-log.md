# **Team Coala🐨**
***
## 팀원 소개
|<img src="https://media.discordapp.net/attachments/918179432664018944/975765055545180170/unknown.png" width="100" height="100"/>|<img src="https://cdn.discordapp.com/attachments/918179432664018944/974216973321916426/unknown.png" width="100" height="100"/>|<img src="https://media.discordapp.net/attachments/918179432664018944/975765123887149106/unknown.png" width="100" height="100"/>|<img src="https://user-images.githubusercontent.com/81334373/168614878-54d7a987-c6a8-43de-ba43-09b3213eb21d.png" width="100" height="100"/>|
|-|-|-|-|
|신성한|정여진|최민혁|최성민|
|[holy-sin](https://github.com/holy-sin)|[duwls8910](https://github.com/duwls8910)|[minheock](https://github.com/minheock)|[sungmin-choi](https://github.com/sungmin-choi)|



## 신성한

- **Position / role** : Back-end / member
- **Stack** : Java Script, Node.js, Express, mysql, JWT, Oauth, Sequelize, Socket.io, EC2, ALB, RDS, Route53, S3, Cloud Front, ACM
<details>
<summary>🧑‍💻Contribution</summary>
<div markdown="1">

- **Basic** 
  - 위키작성, 와이어 프레임작성
- **Back**
  - 채팅방 구현
    - socket.io를 활용한 채팅방 구현
  - 글 작성한 유저가 채팅방 접속 시 접속중 확인 기능
  - 비밀번호 암호화
  - 채팅, 댓글 알림 구현
    - 작성한 유저가 채팅방에 접속되어 있지 않을 경우 채팅 알림 기능
    - 댓글 작성시 댓글 알림 기능
  - Route 분기
  - DB 구축 및 관리
  - CRUD 기능 구현
  - swagger를 이용한 API문서
  - 서버 에러 핸들링
</div>
</details>

## 정여진

- **Position / role** : Full-stack / leader
- **Stack** : 
  - Java Script, Node.js, Express, mysql, JWT, Oauth, Sequelize
  - React, React Query, Redux, React Router, styled Component, Axios
  - EC2, ALB, RDS, Route53, S3, Cloud Front, ACM
<details>
<summary>🧑‍💻Contribution</summary>
<div markdown="1">

- **Basic**
    - 위키작성, 리드미작성
    - DB Diagram 제작
    - 발표자료(PPT, 대본, 발표) ,팀 노션 작성
    - 개발 초기환경 세팅 (사용스택 설치, 서버 - ESLint,Prettier)
- **Front**
    - 컨텐츠 댓글작성, 댓글 리스트 구현
    - 글 작성 유저 채팅방 접속시 표시기능
    - Admin 페이지 구현
        - 권한 있는 유저의 경우만 관리자 페이지 접근하도록 구현
        - 모든유저 정보 강제 탈퇴 권한
        - 모든게시글 삭제 권한
- **Back**
    - 데이터베이스 구축 및 관리
    - Mysql을 이용하여 데이터 저장 (Work bench 사용)
    - Sequelize 를 이용한 테이블, 씨드 생성, 수정, 삭제 (Sequlize-Cli 사용)
    - MVC 패턴을 이용하여 Controller 구축
        - Admin : 유저검색, 탈퇴, 게시글 검색 구현
        - Content : 게시글작성, 수정, 삭제, 게시글 정보가져오기, 댓글 작성, 삭제 구현
        - Contents : 모든 컨텐츠 불러오기, 유저별 컨텐츠 목록 불러오기
        - Users : 로그인, 깃헙 로그인, 로그아웃, 회원가입, 회원탈퇴, 유저정보변경
        - Token : 토큰생성, 쿠키로 토큰전달, 토큰 검증
    - **Deploy**
        - EC2, 로드밸런서, route53, ACM을 이용한 https 인증
        - RDS를 이용한 데이터 관리 (Mysql 사용)
        - S3, CloudFront, route53, ACM을 이용한 https 인증
</div>
</details>

## 최민혁

- **Position / role** : Front-end / member
- **Stack** : js, react, redux, react-query, axios, styled-components
<details>
<summary>🧑‍💻Contribution</summary>
<div markdown="1">

- **Basic** 
  - 위키작성, 와이어 프레임작성
- **Front**
- 1. 회원가입 기능 구현
    - 상태관리를 통한 약관동의 기능 구현
    - 이메일, 패스워드에 대한 유효성 검사
    - 조건 충족시 api 요청후 회원가입 완료 
- 2. 로그인 기능 구현
    - 인풋창 초기화 버튼 기능
    - 아이디 비밀번호 입력시 api 요청후 로그인.
- 3. 마이페이지 기능 구현
    - css를 이용한 btn 툴팁 기능
    - api 요청을 통해 유저의 정보 및 유저가 작성한 게시글 열람 가능
    - useRef 와 firebase를 통해 유저의 이미지 변경
    - username, password 변경 및 회원탈퇴 Modal 기능 구현
- 4. 사이트 로딩 기능
    - 애니메이션 css 를 활용하여 무한으로 360도 회전하는 로딩로고 기능 구현
- 5. 좋아요 기능
    - 각 게시글에 like, unlike 기능 구현
    - total like 가 4자리 이상시 숫자열이 예)2300 => 2.3k 로 치환되는 사용자 친화적인 기능 구현 
- 6. 전체 반응형 적용.
    - css media 키워드를 활용한 반응형 구현
- 7. 로그아웃 기능 구현.
    - logout 버튼 클릭시 api 요청 후 로그아웃이 되고 재 렌더링

</div>
</details>

## 최성민

- **Position / role** : Front-end / member
- **Stack** : react, redux, redux-thunk, react-query, firebase, axios, styled-components 
<details>
<summary>🧑‍💻Contribution</summary>
<div markdown="1">

- **Basic** 
  - 위키작성, 와이어 프레임작성
- **Front**
- 1. 채팅방구현
    - [socket.io](http://socket.io) 를 활용한 채팅방 구현.
    - firebase(Image Storage) 활용한 이미지 전송기능.
    - `react-ace` 라이브러리 활용한 코드에디터 전송기능.
- 2. 사용자가 쓴게시글 에대한 아직 확인못한 알림 기능(댓글, 채팅메세지)
    - 유저가 직접쓴 글에 누군가가 채팅혹은 댓글을 달면 유저에게 왔다는 알림이 가겠끔 구현.
- 3. 무한스크롤 적용
    - `react-query` 메서드 중 infinityQuery 를 활용한 무한스크롤 구현
- 4. 에러,성공, confirm Modal 컴포넌트
    - 재사용성 높여서 하나의 모달창으로 많은 표현을 할 수 있게끔 구현.
- 5. 게시글 작성,수정 페이지 
    - toast ui editor 를 활용하여 게시글 작성, 수정 구현.
    - editor 안에 이미지는firebase(Image Storage) 활용하여 이미지 BackUrl 받아와서  editor에 저장.
- 6. 전체 반응형적용.
    - css media 키워드를 활용한 반응형 구현
- 7. 게시글 컴포넌트 구현
- 8. 게시글 디테일페이지

</div>
</details>