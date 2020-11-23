# 👻 User API
### 전체 유저 목록 조회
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

### 유저 삭제
```
mutation {
  deleteUser(id: 13)
}
```

# 👨‍👩‍👧‍👧 Room API
### 전체 채팅방 목록 조회
```
{
  allRooms {
    id
    avatar
    code
    users {
      id
      nickname
      avatar
      lang
    }
    messages {
      id
      text
      source
    }
  }
}
```

### id값으로 채팅방 조회
```
{
  seeRoomById(id: 1) {
    id
    avatar
    code
    users {
      id
      nickname
      avatar
      lang
    }
    messages {
      id
      text
      source
    }
  }
}
```

### 새로운 채팅방 생성 
```
mutation {
  createRoom(nickname: "hiiii", avatar: "avatar", lang: "en")
}
```

### 채팅방 참여
```
mutation {
  enterRoom(nickname: "test5", avatar: "hi_avatar", lang: "ko", code: "335976")
}
```

# 📧 Message API
### 메시지 생성
```
mutation {
  createMessage(text: "hi", source: "ko", nickname: "yejin", roomId: 1)
}
```