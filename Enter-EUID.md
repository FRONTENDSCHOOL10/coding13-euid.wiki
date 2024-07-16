<div align="center">
  <h1>Enter-EUID</h1>
  <img src="https://github.com/user-attachments/assets/83a7da13-7696-45d2-976e-0036e0570432" width="100px">
</div>

---

## 📣 Notice

### 🔗 links

- **Github** <br>
  [![Github](https://img.shields.io/badge/GitHub-181717.svg?style=for-the-badge&logo=GitHub&logoColor=white)](https://github.com/FRONTENDSCHOOL10/coding13-euid)
- **Figma** <br>
  [![Figma](https://img.shields.io/badge/Figma-F24E1E.svg?style=for-the-badge&logo=Figma&logoColor=white)](<https://www.figma.com/design/46dXAlLTogwpm6NcAF8y0E/EnterEuid-(Custom)?node-id=233-2677&t=welEFRMU5i2DaKwZ-0>)
- **배포 사이트** <br>
  [![Netlify](https://img.shields.io/badge/Netlify-00C7B7.svg?style=for-the-badge&logo=Netlify&logoColor=white)](https://enter-euid.netlify.app/)
- **Backlog** <br>
  [![Backlog](https://img.shields.io/badge/Google%20Sheets-34A853.svg?style=for-the-badge&logo=Google-Sheets&logoColor=white)](https://docs.google.com/spreadsheets/d/12JZ7RWk0aSRp2JUtqCh6k3nWeN5Tn3XSn4Oaqq5ahG4/edit?gid=0#gid=0)

<br />

### 📚 컨벤션

- #### 📍 브랜치 네이밍 컨벤션
  <mark>**feature/기능/개발자 이름**</mark>
  ex) feature/header/joowon
  <div align="left"><img width="60%" alt="git-flow-branch-structure" src="https://github.com/user-attachments/assets/42d05f18-d008-4bec-a613-a21fe1b89249"></div>
  
- #### 📍 커밋 컨벤션

  | Tag        | Description                             |
  |------------|-----------------------------------------|
  | feat:      | 새로운 기능 추가                        |
  | bugFix:    | 버그 수정                               |
  | docs:      | 문서의 수정                             |
  | modify:    | 코드 변경                               |
  | refactor:  | 리팩토링                                |
  | design:    | CSS 등 사용자 UI 디자인 변경            |
  | comment:   | 필요한 주석 추가 및 변경                |
  | style:     | 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 |
  | test:      | 테스트(테스트 코드 추가, 수정, 삭제, 비즈니스 로직에 변경이 없는 경우) |
  | chore:     | 빌드 수정, 패키지 매니저 설정, 운영 코드 변경이 없는 경우(assets image, 패키지 매니저 등) |
  | init:      | 프로젝트 초기 생성                      |
  | rename:    | 파일 혹은 폴더명 수정하거나 옮기는 경우 |
  | remove:    | 파일을 삭제하는 작업만 수행하는 경우    |
  | merge:     | Pull 과정 중 현재 commit과 자동 병합이 일어날 때 |
  | build:     | 새로운 라이브러리 혹은 패키지           |

  ```bash
  feat: 헤더 구현

  - picture 요소로 브랜드 로고 마크업 (webp, avif, png source)
  - 내비게이션 제어를 위한 버튼 컴포넌트 구현
  - 주요 내비게이션 마크업

  Resolves #1
  ```
   ```bash
  type: Subject -> 제목  
  (빈줄)  
  body(Optional) -> 본문  
  (빈줄)  
  footer(생략 가능) -> 꼬리말
  ```
<br />

- #### 📍 코딩 컨벤션
  - HTML/CSS: [NHN 코딩컨벤션](https://nuli.navercorp.com/tool/codingCon)
    - 위의 NHN 컨벤션을 토대로 하되, 일부 사항에 대해서는 아래에 명시된 내용을 기본으로 한다.
      - 1탭의 크기는 공백 4칸이 아닌 공백 2칸으로 한다.
      - 파일, id, class 등의 네이밍은 kebab-case를 사용한다.
      <br>
  - JavaScript: [TOAST UI Javascript 코딩 컨벤션](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION#%EB%AA%A8%EB%93%88)
<br>
<br>

### 📄 요구사항 명세서

- #### ✔️ 기능
  - 슬라이드가 필요한 ui에서는 [**swiper.js**](https://swiperjs.com/)를 사용해주세요.
      - 각 슬라이드를 데이터로 받아 동적으로 렌더링 되도록 만들어주세요.
      - 슬라이드의 `prev`, `next` 버튼도 구현해주세요.
      - 키보드 키로도 작동되도록 구현해주세요.
      <br>
  - [localStorage](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)를 사용하여 “관심 분야 선택 항목”을 저장해주세요. <br>
    <br>
  - “마이크로 애니메이션”이 필요하다면 추가해주세요. <br>
    <br>
  - “회원 가입 기능”을 구현해주세요.
      - 최소한 휴대폰 번호,인증 번호 입력 필드(`input`), 제출 버튼(`button`)을 가지도록 구성해주세요.
      <br>
  - 인증 번호의 유효성을 검사합니다. <br>
      - 휴대폰 번호 : localStorage에 저장된 key값으로 사용됩니다.
      - 인증 번호 : 입력 받은 고유한 ID를 value값으로 가지고 있어야 합니다.
      - 휴대폰 번호와 인증 번호 모두 입력되어 있고, 조건을 만족해야 제출 버튼이 활성화 되도록 구현해주세요.
      <br>
  - 회원 가입을 통해 사용자(user)를 생성하고 관리합니다. <br>
      - 데이터 통신을 통해 유저를 생성하고 관리해주세요
      - 유저의 회원을 탈퇴할 수 있는 기능을 구현해주세요
      - 로그인 된 유저를 인식하여 UI를 다르게 랜더링 해주세요
      - 로그인 되지 않은 사용자면 회원 가입 페이지로 리디렉션 시켜주세요
      - 회원가입 시 중복된 유저가 있는지 체크해주세요
      <br>
  - 기기 거래 화면을 구성해 주세요. <br>
      - 데이터 스키마를 통해 데이터를 설계 후 기기 거래 화면에 해당 데이터를 랜더합니다.
      - 거래 항목 선택 시 디테일 페이지로 들어가 이미지,유저 정보,본문 등을 불러와 랜더합니다.
      <br>
  - 검색 창 기능을 구현해주세요. <br>
      - 검색 기능을 구현해 거래 항목의 text와 일치하는 항목들을 리랜더링 해 주세요.
      - 이벤트의 관리를 위해 `throttle` 또는 `debounce` 를 사용해주세요.
      <br>

- #### ✔️ 웹 접근성
  - 이미지의 경우, 대체 텍스트 제공이 필요합니다. <br>
    <br>
  - 마우스로 조작할 수 있는 기능은 키보드로도 접근 및 조작이 가능해야 합니다. <br>
    <br>
  - 폼 컨트롤은 식별 가능한 레이블이 필요합니다.
  (시각적으로 표현되지 않더라도 스크린 리더가 읽을 수 있게 처리해야 합니다)<br>
    <br>
  - 명도대비는 최소 4.5대 1을 준수해야 합니다. (`24px`, `18px Bold`인 경우, 최소 3대 1까지 허용 → [참고](https://www.w3.org/TR/WCAG22/#contrast-minimum)) <br>
    <br>
  - 좀 더 상세한 웹접근성 가이드 라인 및 [체크리스트](https://www.notion.so/32d50962016c4c90a04c8447298434fc?pvs=21)는 사람인에서 공개한 정보를 참고해 주세요. <br>
  <br>
    

- #### ✔️ 추가로 체크할 체크리스트 (in 사람인 웹 접근성 교육)
  - 어떤 웹 페이지인지 예상할 수 있는 페이지 제목을 설정해 주세요. <br>
    <br>
  - 사용자의 시선의 흐름, 논리적 흐름을 따라 포커스가 이동하도록 UI를 구성해 주세요.
      - 포커스 이동 시 포커스가 화면에서 사라지는 상황이 없도록 해주세요.
      - 웹 페이지의 모든 콘텐츠를 의미있는 순서로 마크업해 주세요.
      - 체크박스, 입력 필드 등 컴포넌트의 값 또는 상태 등의 설정 변경만으로 포커스가 자동으로 이동되지 않도록 해주세요.
      <br>
  - 아이콘이나 기호만으로 정보를 전달하지 않도록 해주세요. <br>
    <br>
  - 헤딩을 명확하고 쉽게 이해할 수 있도록 제공해 주세요. (눈에 보이지 않는 제목은 별도 표기해 주세요.)
      - 페이지의 제목이 페이지 내 최상위 레벨 헤딩(h1)과 연관성이 있는지 검토해 주세요. <br>
      <br>
  - 체크박스, 입력 필드 등 컴포넌트의 값 또는 상태 등의 설정 변경 중 양식이 자동으로 제출되지 않도록 해주세요. <br>
<br>
<br>
