<div align="center">
  <h1>🗓️ Daily Scrum 🗓️</h1>
  <img src="https://github.com/user-attachments/assets/83a7da13-7696-45d2-976e-0036e0570432" width="100px">
</div>

---

## 날짜별 데일리 스크럼 바로가기

- [🗓️ 240708](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240708)
- [🗓️ 240709](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240709)
- [🗓️ 240710](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240710)
- [🗓️ 240711](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240711)
- [🗓️ 240715](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240715)
- [🗓️ 240716](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240716)

---

## 🗓️ 240708

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 주말동안 한 일

- 주말동안 각자 맡은 페이지 마크업<br><br>

### 오늘 할 일

- `@apply` 사용 여부에 대한 토의
  - tailwind 공식 문서에서도 단순히 css를 깔끔해 보이도록 하는 용도라면 사용을 지양할 것을 권장함
  - 추후 웹 컴포넌트를 사용할 예정이기에
  - 결론: 사용하지 않기
    <br>
- 마크업 다듬기 <br><br>
- 여러 페이지가 있는 경우 → 페이지 당 폴더 하나로 만들기<br><br>
- 네이밍 컨벤션(file, id, class) → 하이픈(-) 사용<br><br>
- 애경) 프로필 페이지
  - `<i>` 태그 → img src=”/assets/icon/icon.svg”로 다시 변경할 것
    <br>
- 주원) 홈페이지/상세정보 페이지<br><br>
- 지수) 로그인/회원가입 페이지<br><br>
- 가현) 거래목록 페이지/검색 페이지<br><br>

### Issues

- config와 설정들을 맞추기 위한 브랜치 병합했음.
  <br>

### 추가사항

<br>

---

## 🗓️ 240709

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원** : 홈, 거래글상세 페이지 마크업 및 스타일링 마무리 / Navigation 웹 컴포넌트 완성<br><br>
- **김가현** : 거래 목록, 검색 페이지 마크업 및 스타일링 마무리<br><br>
- **용애경** : 프로필 페이지 마크업 및 스타일링 마무리<br><br>
- **이지수** : 로그인, 카테고리 페이지 마크업 및 스타일링 마무리<br><br>

### 오늘 할 일

- **장주원** : 페이지별 Header 컴포넌트 작성 / 프로필 상세페이지 피그마 시안 수정 / 채팅창 마크업 및 스타일링<br><br>
- **김가현** : 검색 페이지에 최근 검색어 추가 / 검색 결과 페이지 마크업 및 스타일링<br><br>
- **용애경** : 파일정리 때문에 Pull Request에 남긴 코멘트들 수정하지 않은 채로 Merge함, 다시 이슈 만들어서 수정 진행<br><br>
- **이지수** : 채팅목록 페이지 마크업 및 스타일링<br><br>

### Issues

- 최종 목표 확정 → 거래글을 통한 채팅까지 구현하기
  (아래 그림은 데이터베이스 구조임. 추가할 것 보이면 말해주세요!)
  ![Untitled](https://github.com/user-attachments/assets/63c03f34-05ee-4a9d-befa-094e413e1b7f)<br><br>
- 어제 다 못한 파일정리 끝내고 develop 브랜치 수정했음 → develop브랜치 pull 필수!<br><br>
- pocket base 설치 및 초기세팅 완료 → develop브랜치 pull 필수!<br><br>
- 프로필 상세페이지 피그마 시안 수정할 예정(장주원)<br><br>
- 목표가 확정되었으니 해당 페이지들 마크업 끝낸 후에 예전에 작성한 벡로그 체크시작<br><br>

### 추가사항

- 최종 목표 확정에 따른 추가 구현할 페이지
  - 채팅목록 - 이지수 
  - 채팅창 - 장주원 
  - 검색결과 페이지 추가구현 (재사용) - 김가현 
  - 검색 페이지 최근 검색목록 (원래 페이지에 추가) - 김가현 
  - 프로필 상세 ← 장주원
  <br>

---

## 🗓️ 240710

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원** : 헤더 컴포넌트화 / profile-detail 페이지 마크업 & 스타일링<br><br>
- **김가현** : 검색 페이지 최근 검색어 추가 / 검색 결과 페이지 마크업 및 스타일링(진행중)<br><br>
- **용애경** : profile/index.html 코드 정리(접근성 향상), edit-profile/index.html 마크업 & 스타일링<br><br>
- **이지수** : 채팅 목록 페이지(chat/index.html) 마크업 & 스타일링<br><br>

### 오늘 할 일

- **장주원** : profile-detail 페이지 modal창 구현 / 채팅창 페이지 마크업 & 스타일링 / wiki 작성<br><br>
- **김가현** : 검색 결과 페이지 마크업 및 스타일링 / 작업한 페이지 코드 리팩토링<br><br>
- **용애경** : edit-profile/index.html UX 개선, 마크업 수정, profile, edit-profile screen size md까지 반응형으로 구현.<br><br>
- **이지수** : start랑 category수정…<br><br>

### Issues

- edit-profile/index.html UX 문제 발견 → 수정 완료
  - 해결 방안
    - `<h1>프로필 카드</h1>` 로 변경(`sr-only`)
    - 상단 sticky banner 삭제
    - 기존 “프로필 카드” 삭제, <(뒤로가기) 버튼으로 변경<br><br>
- src/assets/icon에 `sacn.svg` 파일 이름 수정 필요, 해당 svg 사용한 모든 파일에서 수정할 것. → `qr.svg`로 수정함(사용한 파일 chat/index.html도 수정완료)<br><br>
- 모든 index.html에 `<body>` 태그 안 내용을 `id="app"` 으로 감싸기.<br><br>
- 반응형 구현
  - **폰트 크기**
    - xs: 기존 폰트 크기에서 한 사이즈 키우기
    - sm: xs 폰트 크기에서 한 사이즈 키우기
    - (text-sm-group 이런 식으로 폰트사이즈 묶음을 tailwind.css에 추가했음)<br><br>
  - **icon(svg)**, **margin**, **padding**
    - xs: 기존 크기 \* 1.4
    - sm: 기존 크기 \* 1.8<br><br>
  - **img(.png, .svg)**
    - rem: (기존 크기 / 20 * 100) vw = (기존크기*5)rem
    - px: (기존 크기 / 320 \* 100) vw <br><br>

### 추가사항

- [CANVA](https://www.canva.com/ko_kr/) 가입하기<br>[![alt text](https://img.shields.io/badge/Canva-00C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)](https://www.canva.com/ko_kr/)<br><br>
- **안전한 merge/rebase 과정**
  - `feature/기능` 브랜치의 변경사항을 커밋한다.
  - `git switch develop` 명령으로 `develop` 브랜치로 이동한다.
  - `git pull` 명령으로 최신 내용으로 업데이트 한다.
  - `git switch feature/기능` 브랜치로 이동한다.
  - `git merge develop` 명령으로 업데이트 된 `develop` 브랜치의 내용을 `feature/기능` 브랜치에 병합한다.
  - 충돌이 발생했다면 충돌이 발생한 파일을 모두 찾아서 충돌을 해결하고 저장한다.
  - 충돌 해결 후 커밋을 하고 프로젝트 저장소로 `push` 한다.
    <br><div align="center">
  <h1>🗓️ Daily Scrum 🗓️</h1>
  <img src="https://github.com/user-attachments/assets/83a7da13-7696-45d2-976e-0036e0570432" width="100px">
</div>

---

## 날짜별 데일리 스크럼 바로가기

- [🗓️ 240708](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240708)
- [🗓️ 240709](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240709)
- [🗓️ 240710](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240710)
- [🗓️ 240711](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240711)
- [🗓️ 240715](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240715)
- [🗓️ 240716](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#%EF%B8%8F-240716)

---

## 🗓️ 240708

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 주말동안 한 일

- 주말동안 각자 맡은 페이지 마크업<br><br>

### 오늘 할 일

- `@apply` 사용 여부에 대한 토의
  - tailwind 공식 문서에서도 단순히 css를 깔끔해 보이도록 하는 용도라면 사용을 지양할 것을 권장함
  - 추후 웹 컴포넌트를 사용할 예정이기에
  - 결론: 사용하지 않기
    <br>
- 마크업 다듬기 <br><br>
- 여러 페이지가 있는 경우 → 페이지 당 폴더 하나로 만들기<br><br>
- 네이밍 컨벤션(file, id, class) → 하이픈(-) 사용<br><br>
- 애경) 프로필 페이지
  - `<i>` 태그 → img src=”/assets/icon/icon.svg”로 다시 변경할 것
    <br>
- 주원) 홈페이지/상세정보 페이지<br><br>
- 지수) 로그인/회원가입 페이지<br><br>
- 가현) 거래목록 페이지/검색 페이지<br><br>

### Issues

- config와 설정들을 맞추기 위한 브랜치 병합했음.
  <br>

### 추가사항

<br>

---

## 🗓️ 240709

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원** : 홈, 거래글상세 페이지 마크업 및 스타일링 마무리 / Navigation 웹 컴포넌트 완성<br><br>
- **김가현** : 거래 목록, 검색 페이지 마크업 및 스타일링 마무리<br><br>
- **용애경** : 프로필 페이지 마크업 및 스타일링 마무리<br><br>
- **이지수** : 로그인, 카테고리 페이지 마크업 및 스타일링 마무리<br><br>

### 오늘 할 일

- **장주원** : 페이지별 Header 컴포넌트 작성 / 프로필 상세페이지 피그마 시안 수정 / 채팅창 마크업 및 스타일링<br><br>
- **김가현** : 검색 페이지에 최근 검색어 추가 / 검색 결과 페이지 마크업 및 스타일링<br><br>
- **용애경** : 파일정리 때문에 Pull Request에 남긴 코멘트들 수정하지 않은 채로 Merge함, 다시 이슈 만들어서 수정 진행<br><br>
- **이지수** : 채팅목록 페이지 마크업 및 스타일링<br><br>

### Issues

- 최종 목표 확정 → 거래글을 통한 채팅까지 구현하기
  (아래 그림은 데이터베이스 구조임. 추가할 것 보이면 말해주세요!)
  ![Untitled](https://github.com/user-attachments/assets/63c03f34-05ee-4a9d-befa-094e413e1b7f)<br><br>
- 어제 다 못한 파일정리 끝내고 develop 브랜치 수정했음 → develop브랜치 pull 필수!<br><br>
- pocket base 설치 및 초기세팅 완료 → develop브랜치 pull 필수!<br><br>
- 프로필 상세페이지 피그마 시안 수정할 예정(장주원)<br><br>
- 목표가 확정되었으니 해당 페이지들 마크업 끝낸 후에 예전에 작성한 벡로그 체크시작<br><br>

### 추가사항

- 최종 목표 확정에 따른 추가 구현할 페이지
  - 채팅목록 - 이지수 
  - 채팅창 - 장주원 
  - 검색결과 페이지 추가구현 (재사용) - 김가현 
  - 검색 페이지 최근 검색목록 (원래 페이지에 추가) - 김가현 
  - 프로필 상세 ← 장주원
  <br>

---

## 🗓️ 240710

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원** : 헤더 컴포넌트화 / profile-detail 페이지 마크업 & 스타일링<br><br>
- **김가현** : 검색 페이지 최근 검색어 추가 / 검색 결과 페이지 마크업 및 스타일링(진행중)<br><br>
- **용애경** : profile/index.html 코드 정리(접근성 향상), edit-profile/index.html 마크업 & 스타일링<br><br>
- **이지수** : 채팅 목록 페이지(chat/index.html) 마크업 & 스타일링<br><br>

### 오늘 할 일

- **장주원** : profile-detail 페이지 modal창 구현 / 채팅창 페이지 마크업 & 스타일링 / wiki 작성<br><br>
- **김가현** : 검색 결과 페이지 마크업 및 스타일링 / 작업한 페이지 코드 리팩토링<br><br>
- **용애경** : edit-profile/index.html UX 개선, 마크업 수정, profile, edit-profile screen size md까지 반응형으로 구현.<br><br>
- **이지수** : start랑 category수정…<br><br>

### Issues

- edit-profile/index.html UX 문제 발견 → 수정 완료
  - 해결 방안
    - `<h1>프로필 카드</h1>` 로 변경(`sr-only`)
    - 상단 sticky banner 삭제
    - 기존 “프로필 카드” 삭제, <(뒤로가기) 버튼으로 변경<br><br>
- src/assets/icon에 `sacn.svg` 파일 이름 수정 필요, 해당 svg 사용한 모든 파일에서 수정할 것. → `qr.svg`로 수정함(사용한 파일 chat/index.html도 수정완료)<br><br>
- 모든 index.html에 `<body>` 태그 안 내용을 `id="app"` 으로 감싸기.<br><br>
- 반응형 구현
  - **폰트 크기**
    - xs: 기존 폰트 크기에서 한 사이즈 키우기
    - sm: xs 폰트 크기에서 한 사이즈 키우기
    - (text-sm-group 이런 식으로 폰트사이즈 묶음을 tailwind.css에 추가했음)<br><br>
  - **icon(svg)**, **margin**, **padding**
    - xs: 기존 크기 \* 1.4
    - sm: 기존 크기 \* 1.8<br><br>
  - **img(.png, .svg)**
    - rem: (기존 크기 / 20 * 100) vw = (기존크기*5)rem
    - px: (기존 크기 / 320 \* 100) vw <br><br>

### 추가사항

- [CANVA](https://www.canva.com/ko_kr/) 가입하기<br>[![alt text](https://img.shields.io/badge/Canva-00C4CC.svg?style=for-the-badge&logo=Canva&logoColor=white)](https://www.canva.com/ko_kr/)<br><br>
- **안전한 merge/rebase 과정**
  - `feature/기능` 브랜치의 변경사항을 커밋한다.
  - `git switch develop` 명령으로 `develop` 브랜치로 이동한다.
  - `git pull` 명령으로 최신 내용으로 업데이트 한다.
  - `git switch feature/기능` 브랜치로 이동한다.
  - `git merge develop` 명령으로 업데이트 된 `develop` 브랜치의 내용을 `feature/기능` 브랜치에 병합한다.
  - 충돌이 발생했다면 충돌이 발생한 파일을 모두 찾아서 충돌을 해결하고 저장한다.
  - 충돌 해결 후 커밋을 하고 프로젝트 저장소로 `push` 한다.
    <br>

---

## 🗓️ 240711

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원**
  - 완료
    - chat-content 페이지 마크업 & 스타일링
    - home, exchange-detail, chat-content 페이지 반응형 UI 작업<br><br>
  - 미완료
    - profile-detail 페이지 modal창 구현
    - wiki 작성
    <br><br>
- **김가현**
  - 완료 : 검색 결과 페이지 마크업 및 스타일링 + 반응형 UI
    ![2024-07-10 11 52 17](https://github.com/user-attachments/assets/a1a6ebbf-f235-4bfb-a3a1-ab7b3b03717e)
    <br><br>
  - 미완료 : 작업한 페이지 코드 리팩토링
    <br><br>
- **용애경** : edit-profile/index.html UX 개선, 마크업 수정, profile, edit-profile screen size md까지 반응형으로 구현.
  - 완료
    - edit-profile/index.html UX 개선<br>
      <img width="200" alt="스크린샷 2024-07-11 오후 1 04 51" src="https://github.com/user-attachments/assets/185ad385-a256-49ba-9c7e-9eb6d6f0d43c"><br>
    - 마크업 수정
    - profile/index.html, edit-profile/index.html screen size md까지 반응형으로 구현<br><br>
  - 미완료<br><br>
- **이지수**
  - 완료
    - start랑 category 마크업 수정, start, category, chat 반응형 UI 작업<br><br>
  - 미완료
    - login, signup 페이지 반응형 UI 작업<br><br>

### 오늘 할 일

- **장주원** : profile-detail 페이지 반응형 UI 작업 및 modal창 구현<br><br>
- **김가현** : 작업한 페이지(거래 목록, 검색) 코드 리팩토링 / 반응형 UI 작업<br><br>
- **용애경** : wiki 작성, edit-profile/index.html 4기 글자 수정<br><br>
- **이지수** : login, signup 페이지 반응형 UI 작업<br><br>

### Issues

- 작성했던 벡로그 체크하고 → 체크완료 → 앞으로 하나씩 해결<br><br>
- 포켓베이스에 데이터베이스를 조금 채워놔야 작업하기 수월함. + 포켓베이스 정상적으로 되는지 확인 후 각자 기능구현<br><br>
- 링크 페이지끼리 연결 확인하기 → 각자 구현중인 페이지 push할 때 본인이 맡은 페이지 연결부 확인 후 추가<br><br>
- Netlify 배포 잘 되는 것 같음.<br><br>

### 추가사항
- 접근성 체크리스트 <- 슬비쌤의 필수목록 + 추가하고 싶은거 추가해서 각자 맡은 페이지 한번 체크 슥 하고 넘어갑시다<br><br>
- 아이콘 전부 정적 자산으로 (public폴더로) ㄱㄱ<br><br>
- svg sprite로 사용하는건 시간을 많이 잡아먹어서 나중에 시간 남으면 개선할 사항으로 남겨놓읍시다<br><br>
- 이미지 lazy 처리는 서버에서 불러오는 데이터만 하는걸로 (나머지는 거의 다 레이아웃에 들어가는 아이콘이니까)<br><br>
- 파일을 서버로 보낼 때 webp로 변환해주는 npm패키지 사용법 알아보기<br><br>
  <br>


---

## 🗓️ 240711

[🆙 맨 위로 바로가기](https://github.com/FRONTENDSCHOOL10/coding13-euid/wiki/Daily-Scrum#)

### 어제 한 일

- **장주원**
  - 완료
    - chat-content 페이지 마크업 & 스타일링
    - home, exchange-detail, chat-content 페이지 반응형 UI 작업<br><br>
  - 미완료
    - profile-detail 페이지 modal창 구현
    - wiki 작성
    <br><br>
- **김가현**
  - 완료 : 검색 결과 페이지 마크업 및 스타일링 + 반응형 UI
    ![2024-07-10 11 52 17](https://github.com/user-attachments/assets/a1a6ebbf-f235-4bfb-a3a1-ab7b3b03717e)
    <br><br>
  - 미완료 : 작업한 페이지 코드 리팩토링
    <br><br>
- **용애경** : edit-profile/index.html UX 개선, 마크업 수정, profile, edit-profile screen size md까지 반응형으로 구현.
  - 완료
    - edit-profile/index.html UX 개선<br>
      <img width="200" alt="스크린샷 2024-07-11 오후 1 04 51" src="https://github.com/user-attachments/assets/185ad385-a256-49ba-9c7e-9eb6d6f0d43c"><br>
    - 마크업 수정
    - profile/index.html, edit-profile/index.html screen size md까지 반응형으로 구현<br><br>
  - 미완료<br><br>
- **이지수**
  - 완료
    - start랑 category 마크업 수정, start, category, chat 반응형 UI 작업<br><br>
  - 미완료
    - login, signup 페이지 반응형 UI 작업<br><br>

### 오늘 할 일

- **장주원** : profile-detail 페이지 반응형 UI 작업 및 modal창 구현<br><br>
- **김가현** : 작업한 페이지(거래 목록, 검색) 코드 리팩토링 / 반응형 UI 작업<br><br>
- **용애경** : wiki 작성, edit-profile/index.html 4기 글자 수정<br><br>
- **이지수** : login, signup 페이지 반응형 UI 작업<br><br>

### Issues

- 작성했던 벡로그 체크하고 → 체크완료 → 앞으로 하나씩 해결<br><br>
- 포켓베이스에 데이터베이스를 조금 채워놔야 작업하기 수월함. + 포켓베이스 정상적으로 되는지 확인 후 각자 기능구현<br><br>
- 링크 페이지끼리 연결 확인하기 → 각자 구현중인 페이지 push할 때 본인이 맡은 페이지 연결부 확인 후 추가<br><br>
- Netlify 배포 잘 되는 것 같음.<br><br>

### 추가사항
- 접근성 체크리스트 <- 슬비쌤의 필수목록 + 추가하고 싶은거 추가해서 각자 맡은 페이지 한번 체크 슥 하고 넘어갑시다<br><br>
- 아이콘 전부 정적 자산으로 (public폴더로) ㄱㄱ<br><br>
- svg sprite로 사용하는건 시간을 많이 잡아먹어서 나중에 시간 남으면 개선할 사항으로 남겨놓읍시다<br><br>
- 이미지 lazy 처리는 서버에서 불러오는 데이터만 하는걸로 (나머지는 거의 다 레이아웃에 들어가는 아이콘이니까)<br><br>
- 파일을 서버로 보낼 때 webp로 변환해주는 npm패키지 사용법 알아보기<br><br>
  <br>
