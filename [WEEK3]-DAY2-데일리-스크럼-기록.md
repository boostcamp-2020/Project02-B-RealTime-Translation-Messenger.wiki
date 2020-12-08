# 📅 DAY 2 스크럼 (12.08 화)

## ✅ Done

### iOS
- chatDrawer panGesture 버그 모두 수정
- Launch Screen 구현
- 오토스크롤 이슈 해결
- 메시지 중복 구독 처리
- Keychain 구현
- 음성인식 버튼 및 키보드 처리
- UI 개선

### Web
- merge 하기😈
    - 본인이 채팅을 입력했을때, 오른쪽에 뜨지 않는 문제 해결
    - 채팅이 실시간으로 보여지지 않는 문제 해결
- 토큰으로 해당 user의 정보를 가져오는 API 추가
- 특정 timestamp 시점 이후의 message를 반환하는 API 추가
- 해당 룸의 사용자 삭제 여부를 구독하는 API 생성
- 음성 인식 테스트 성공

## 🤦‍♂️ Problem
- allMessageByTime을 하게 되면 메시지가 너무 많이 보내지는 문제가 발생할 수 있다!
- API 오늘 완성해서 서버에 배포하기!!!

## 🔥 Todo

### iOS
- UnitTest 작성 및 Refactoring
- Token 반영 

### Web
- [0] merge 하기😈
- [1] allMessagesById 번역(token user 정보를 기반으로 번역하기)
- [2] 채팅을 새로 작성하는 경우, 본인이 쓴 채팅이 오른쪽에 위치하도록 수정
- [3] 본인이 쓴 채팅에 번역문도 같이 보여주기
- [4] 채팅방에서 유저가 들어오거나 나가면 ChatLog에 보여주기
- [5] pagination 적용하기
- 번역되는 언어 변경하기(채팅방에 들어온 사람들의 언어 중 가장 많은 언어로 번역하기)
- [6++] 음성인식 테스트

