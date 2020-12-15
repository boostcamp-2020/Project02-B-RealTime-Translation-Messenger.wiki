# DAY3 12.15(화) 회의록

## 🕸 WEB 개별 회의
### WEB 발표 주제 후보
1. UX/UI + 번역 로직
2. GraphQL + authorziation

### WEB 오늘 할 일
#### 서버
- 서버 에러 핸들링
    - 틀 같이 잡고 분업
    
    - 예외처리
        - 사용자 생성 실패했을 때 예외처리
        - createRoom/enterRoom 예외처리
        - if(!nickname) throw new Error(닉네임은널일수없음)
        - 방코드 예외처리
    - error log 찍기 (graphql-yoga도 formatError 제공)
    - ~님이 입장하셨습니다.
        - {source: in, text: nickname}
        - systemMessage(nickname, lang) -> ~님이 입장하셨습니다 or ~ enter room.

#### 프론트
- 에러 핸들링(사용자 생성, createRoom/enterRoom)
- input창 고정
- 중국어 + 일본어 localization
- client validUser 예외처리
    - token이 없는 경우 예외처리 -> redirect

## 데모 전까지 할 일
- 수요일 api 테스트코드 + 발표 ppt 만들기
- 목요일 리팩토링
