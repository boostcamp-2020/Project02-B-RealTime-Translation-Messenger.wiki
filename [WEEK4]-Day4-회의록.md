# 12/10 회의록

## 멘토님과의 두근두근 미팅 😎

### 🕸 Web

1. 채팅 메시지 타입
   - 채팅 메시지의 타입을 크게 일반적인 채팅 내용 또는 누군가의 입장 퇴장과 같은 알람 메시지의 타입을 나눠서 저장한다.

2. 테스팅
   - 단위 테스트부터 아주 작은 단위로 하면 추후 수정과 관리가 용이하다.

3. 언어 Localization
    - 현업에서는 따로 번역해서 엑셀로 넘겨 주시면 받아서 json으로 추출해서 사용하신다고 한다.

4. 버그이슈 현업에서는 어떻게 해결하는가?
    - bug 브랜치에서 버그 해결하고 (급박해서) PR은 안날리고 바로 머지함


### 🍏 iOS 

- CollectionView AutoResizing Cell
    - Estimated Size로 계산 + AutoLayout 적용해서 재배치
    - 두개의 차이가 클수록 성능 하락 및 버그 발생 가능성 증가
    - 언젠가 Texture를 공부해서 사용해봐야겠다
    - Texture 안 하면 직접 cell size 계산하는게 좋음!
- 오디오 세션 - AVFoundation, Audio ToolBox, CoreAudio
    - 세 개가 중복 또는 서로 묻히는 가능성 있음..
- 엔드포인트 통합을 위한 서버 중계 번역 vs 퍼포먼스를 위한 직접 접근
    - 현재 프로젝트 수준에서는 어느쪽을 택해도 무방하나 실제 프로덕트 수준에서는 서버 중계 번역이 맞다
    - 서버 중계 번역을 선택! (+ iOS에서 직접 papagoAPI 요청 가능하게 코드는 남겨 놓기)
- Drive vs signal

> 오늘부터 프로젝트 마무리 까지 우리가 할 일
- 앱이 Suspend상태가 되었을 때, 돌아온 유저가 이전의 메시지를 받을 수 있는 기능 구현
- 서버 변경사항 적용 (subscription token)
- 메시지 셀 Height 계산
- 파파고API Manager -> 서버API로 교체
- 직전에 급하게 때려박아 넣은 SpeechManager Locale 처리
- 채팅방에 입장하기 전에 무조건 이전 대화방에서는 퇴장시키기
- 설정 화면 및 설정 기능 (mic버튼 및 나랑 같은 언어로 번역되는 것을 받을지 말지)
- 죽을놈에 버튼애니메이션 완벽한 안정화
- '네비게이션 나가기 버튼 처리'
- (정말 가능하다면 🙏 - 도전 과제) Chat Room history || 채팅방 목록 // Core Data
- Wiki 문서 작업
- ReadMe 문서 작업
- 네트워킹 데이 준비 (발표 준비)

## 개별 회의

### 🕸 Web

> 오늘 Todo
- 1순위: apollo server로 바꾸기😈
    - subscription에도 token 인증 적용
    - [참고1 - stackoverflow](https://stackoverflow.com/questions/61467065/subscriptions-not-working-on-apollo-server-express)
    - [참고2 - 공식문서](https://www.apollographql.com/docs/apollo-server/data/subscriptions/)
- apollo client에서 ws protocol로도 token 넘겨주기
- 클라이언트 배포 CORS 문제 해결
- 언어 감지 API가 반환하는 language가 번역 API에 없는 경우
    - 예외 처리: 


> 미래의 우리가 할거
- 메세지 보냈는데 안 생성된 경우에 대한 에러처리
    - 원본은 무조건 보내자❗
    - 번역이 안되는 문자열의 경우 빈문자열로 보내자❗
