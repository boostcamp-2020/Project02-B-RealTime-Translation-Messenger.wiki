## 코딩 컨벤션
- 모든 함수는 화살표 함수로
- server, client 공통 ES 모듈(import/export) 사용하기
- [css ordering convention](https://webdesign.tutsplus.com/articles/outside-in-ordering-css-properties-by-importance--cms-21685)

![css ordering convention](https://user-images.githubusercontent.com/26537048/99348497-129b8e80-28dd-11eb-85bd-fc0f52d3ca55.png)

> `.eslintrc.js`
```js
module.exports = {
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  extends: ['airbnb-base', 'plugin:prettier/recommended'],
  rules: {
    'linebreak-style': 0, // 일관된 줄바꿈 스타일 적용 x
    'import/no-unresolved': 0, // missing imports 에러 제거
    'import/extensions': 0, // 일관성 있는 import path를 위한 규칙(모든 import문에서 확장자를 명시하지 않음) x
    'consistent-return': 0, // do not require `return` statements to either always or never specify values
    'prettier/prettier': 0,
    'no-unused-vars': 1,
  },
  settings: {
    'import/resolver': {
      alias: {
        map: [
          ['@api', './src/api'],
        ],
      },
    },
  },
};
```


## 네이밍 컨벤션

### client
- 컴포넌트명: UpperCamelCase
- 나머지: lowerCamelCase

### server
- all: lowerCamelCase