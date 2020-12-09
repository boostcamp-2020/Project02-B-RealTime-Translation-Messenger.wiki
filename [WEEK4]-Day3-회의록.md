# 12/09 회의록

- 1순위 - 캐싱 문제 해결 (이현)
    - 정말 버그 없어야 됨
    - 다른 기능 동작 잘 하는지 봐야 됨 😈

- 2순위 - input에서 번역해서 보여줄 언어 선정 (태경)
    - api에 언어 감지 추가하기
    - input 오른쪽에 보여질 translatedText 언어 선정 알고리즘 구현
    - 한국인이 영어 사용 => 원본: 영어 번역본: 한국어
    - [papago 언어감지 api](https://www.ncloud.com/product/aiService/papagoRomanizer)

- 3순위 - alert (예진)
    - newUser, deleteUser api에 페이크메세지 넣는 로직 추가    
    - 복사 시 alert 제거하고 팝업으로 애니메이션 😈
    - animation 추가하기 😈😈😈

```js
// deleteUser API 예시
const newMessage = prisma.message.create(nick:'', avatar '' text:  '{ nickname: true, text: 'user가 나갔다' isAlarm: true }')
pubsub.publish(trigger.newMessage, {
    newMessage,
}
```

- 맨토님 미팅 전에 서버에 클라 배포