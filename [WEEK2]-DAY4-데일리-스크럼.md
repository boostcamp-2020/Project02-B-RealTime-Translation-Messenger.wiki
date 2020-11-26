# 📅 DAY 4 스크럼 (11.26 목)

## ✅ Done

### iOS
- 테스트를 위한 간단한 뷰 구현
- Socket 통신 테스트 대성공
- 메시지 전송 및 메시지 수신 API 및 Socket 연결
- 채팅방 화면 구현
- 앱 아이콘 및 color 추가

### Web
- Skeleton UI 만들었습니다.
    - 대화방 입장, 참여, 채팅이 가능한 Test client 만듬
- API 수정
    - 해당 방의 채팅만 볼 수 있도록 subscription filter 추가


## 🤦‍♂️ Problem

- 기존의 채팅은 어떻게 처리? 보여줄 것인가? 보여주지 않을 것인가?

## 🔥 Todo

### iOS
- 채팅화면 View 구성
- 채팅화면 로직 및 구조 개선

### Web
- API 수정
    - 메세지 생성 API가 받는 사용자 정보 변경
        - 사용자 닉네임 중복을 허용하기로 결정
        - nickname 대신 user id를 참조해 사용자를 식별

- FrontEnd 개발 환경 설정
    - webpack, eslint/prettier, babel, tsconfig
