# 📅 DAY 1 스크럼 (12.07 월)

## ✅ Done

### iOS
- 코드 정리 및 리팩토링
- 음성인식버튼 애니메이션 구현
- 말풍선 말꼬리 구현
- 세부 뷰 Coordinator패턴 적용

### Web
- server 리펙토링
    - passport & passport jwt
    - enterRoom & createRoom 시 JWT 토큰 발급
    - enterRoom & createRoom 제외하고 인증 middleware 추가
    - 사용자 리스트를 subscription하는 API 추가
    - allMessagesById pagination 추가
- client 리펙토링
    - room code 입력받는 부분 리펙토링
    - otp 리펙토링
- 채팅방 ui 수정
- 실시간 채팅 번역 구현
    - [server] translation API 추가

## 🤦‍♂️ Problem
- 채팅 리스트 밑에서부터 보여주기

## 🔥 Todo

### 공통

### iOS
- merge하면서 파일 깨진거 수정
- 뭐할지 정하기
- 잔버그 수정

### Web
- merge 하기😈
- 음성인식버튼 이벤트 구현
- allMessagesById 번역(token user 정보를 기반으로 번역하기)