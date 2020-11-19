# DAY 3 회의록
> 11.18(수) 1:00 ~ 7:00

## Part별 회의

### iOS 개별 회의
#### use case별 API
- 대화방 만들기
    -> query: 대화방 code, ID.....
- 대화방 참가하기
    -> query: 상대방 정보, ...., socket 연결
- 대화방(채팅)
    -> query: 퇴장이후 쌓인 메시지
    -> socket
```
<추가 선택 구현 사항>
- 로그인
    -> query: 토큰
- 회원가입
    -> query: 토큰이나 뭐 로그인정보 같은거
- (대화방 목록)
    -> query: 대화방 정보 목록
```

#### TODO
- view wireframe

### WEB 개별 회의

#### prisma2 환경 구축
- `prisma generate`: Reads all above mentioned information from the Prisma schema to generate the correct data source client code (e.g. Prisma Client).
- `prisma migrate save --experimental`: Reads the data sources and data model definition to create a new migration.
- [참고](https://medium.com/wasd/prisma2-%EC%82%AC%EC%9A%A9%EA%B8%B0-70c8517539d)

#### DONE
- prisma2 환경 구축

#### TODO
- prisma, graghQL, Apollo 공부
- db table 생성
- user 테이블 조회, 생성 api 테스트
- server 배포

## 공통 회의
