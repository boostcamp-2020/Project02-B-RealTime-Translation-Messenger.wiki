# 📅 DAY 5 스크럼 (11.27 금)

## ✅ Done

### iOS
- 채팅 UI 개선
- 내부 구조 개선 리팩토링

### Web
- skeleton UI 수정
- Prisma delete cascade bug 해결
    - gql문 -> sql문
- FrontEnd 개발 환경 세팅
    - tsconfig, eslint/prettier, webpack/babel setting

## 🤦‍♂️ Problem
- 🕸 Server의 Schema.json 개선이 필요해요!! 😇 😡 
- 🍎 Socket통신 시작을 viewDidLoad에서 할 것인가, viewWillAppear에서 할 것인가?
    - ViewDidLoad에서 하면, 바인딩이 호출되지 않아 문제가 발생
    - 현재는 viewWillAppear에서 하고 있으나, 추가적인 학습 후 유지 혹은 변경

## 🔥 Todo
- 구체적인 UI 작업
    - AdobeXD

### iOS
- 채팅 Cell 이미지 등 추가
- Cell deque 구조 개선 시도
- 새로운 메시지 추가시 오토스크롤
- 네트워크 Layer 구조 개선
- issue 정리 & PR & master Merge

### Web
- Component 설계
- Global style & theme provider 추가
- UI 추가 작업
