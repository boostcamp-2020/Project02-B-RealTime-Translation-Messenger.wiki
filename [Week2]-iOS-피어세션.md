# 피어세션 13

## 참가자 🙉

> Project02 - A iOS S006_김근수 S012_김영렬
> Project02 - B iOS S026_송민관 S037 윤병휘 
> Project03 - A iOS S030_양어진 S050_정재명

## MVVM with Rx or Combine
- 코드 공유 및 토론
- 어려운 점들 공유

## MVVM with PropertyWrapper

- 무엇을 프로퍼티래퍼로 쓰시나요???
- SwiftUI에서는 바인딩을 프로퍼티래퍼로 하더라구요!
- @State, @ObservedObject, @Binding, @Environment... 와 같은 것들. :+1: 


## 데이터 관리 어떻게?

- Tokens를 전체에서 사용하게 되는데 이를 어떻게 관리하면 좋을까
- 참고: [composable 아키텍처](https://www.pointfree.co/episodes/ep100-a-tour-of-the-composable-architecture-part-1)


## Data source. 관리 어떻게?
- RxDataSource 라이브러리 정말 넣어야 해?
    - Rx 쓰기로 했으면 넣으면 되지!
    - 대신 내부 동작 구조를 잘 알고 사용!
    - 내부적으로 snapshot을 찍는 것 같으므로 써야할듯!
    - 뜯어서 직접 만들면 베스트

## Socket Connection 언제?
- ViewDidLoad vs ViewWillAppear
- ViewModel 생성하기 전에? (View bind 하기전?)