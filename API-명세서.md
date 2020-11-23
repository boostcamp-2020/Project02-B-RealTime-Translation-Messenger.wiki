## User API
### 모든 유저 정보 조회
```
{
  allUsers {
    id
    nickname
    avatar
    password
    lang
    rooms {
      id
      avatar
      code
    }
  }
}
```

### 유저 생성
```
mutation {
  createUser(nickname: "test", avatar: "test_avatar", password: "ddd", lang: "ko")
}
```

## Room API
