# 📅 DAY 3 스크럼 (12.02 수)

## ✅ Done

### iOS
- Coordinator 패턴 적용
- Observable 형식 통일
- User data 수정
- DateFormatter localization
- 채팅화면 NavigationBar 이슈 해결
- 채팅화면 구현 내용 합병 및 안정화
- 채팅화면 및 채팅Drawer Cell 수정
- ChatDrawer 기능 및 네트워크 구현
- 간단한 리팩토링
- 번역 메시지 출력 기능

### Web
- Global style, theme 설정
- Home 화면 html, css 구현
    - 랜덤 아바타 생성
    - 닉네임 입력
    - 언어 선택 기능 구현
- Button component추가
- Modal 중간 완성

## 🤦‍♂️ Problem
- 날짜뱃지를 Hidden하였을 때 영역은 사라지지 않아 Cell간 Inset이 너무 큼
    - 날짜뱃지 높이를 함께 줄이는 방식으로 해결!
- typescript alias 설정 문제
- typescript props type 문제

## 🔥 Todo

### 공통

### iOS
- 음성 인식 가벼운 UI
- 음성 인식 기능 구현
- 내가 보낸 메시지 번역 기능 구현

### Web
- Home 화면 완성하지 못한 부분 보완
    - Modal
    - Localization- 
- Room 화면 html, css 구현
- [server] getMessagesAfterTime