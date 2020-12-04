# 📅 DAY 5 스크럼 (12.04 금)

## ✅ Done

### iOS
- 버그 수정
- 코드 정리
- 음성 입력 화면에서 메시지 전송 기능 구현
- 음성인식 화면 내부 구조 개선
- NCP papago API 추가
- 채팅방 음성인식 버튼 제스쳐
- 번역된 메시지 별도 메시지셀 구분

### Web
- Home 화면 합치기
    - 방 번호 복사하기 Modal 구현
    - 언어 Localization
- Room 화면 UI 작업
    - Header, Side Bar
    - 채팅방 메세지
    - 채팅방 Input

## 🤦‍♂️ Problem
- API 수정이 필요해 보인다. (새로운 Subscription 필요)
- CORS 문제 🤦‍♀️ 가 등장했다.
- 핸들러 옵셔널 처리 때문에 음성 녹음 부분에서 디버깅을 하면서 시간을 많이 썼다 🥲
- 음성인식 화면에 RooomID를 전달할 것인가, 채팅화면으로 메시지를 전달 할 것인가?

## 🔥 Todo

### 공통

### iOS
- 작업 내용 병합
- 2개 국어 추가
- 배포

### Web
- Room 화면 합치기!
- API 수정
    - Subscription에 roomById에서 사용자 정보를 