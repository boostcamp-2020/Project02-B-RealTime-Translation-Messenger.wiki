# DAY 2 회의록
> 11.24(화) 1:30 ~ 7:00

## Part별 회의

## 🍎 iOS 개별 회의
- ReactorKit 단방향 흐름 및 Binding 구조 짝 프로그래밍을 통해 잡았습니다.
- 이미지를 Load 하는 부분?
    - Reactor 또는 모델에서 UIKit을 import 해서 UIImage로 변환해서 줘야할까요?
    - Reactor와 Model에서는 url만 전달하고, View에서 하는 것이 더 자연스럽지 않을까요?
    - View에서 Load하고 캐싱을 함께 진행하기 위해 Kingfisher 사용
- 이미지 랜덤 설정 Action시 다른 텍스트필드 등의 애니메이션이 영향 받는 문제
    - 다른 state 영향 안 받게 상태 및 스트림 수정
- pickerView를 처음 킬 때, 첫번째 row가 selected로 인식이 안되는 문제
    - 자료 검색 결과, delegate로 처음 위치를 선택하도록 코드로 강제
- LanguageSelection ActionView에서 HomeViewController와 데이터(언어 선택) 전달 Issue
    - 함께 여러가지 고민 결과, Subject를 ActionView에 주입하고, 그것을 observe하여 Reactor의 Action으로 전달.

## 🕸 Web 개별 회의

### 🔥 앞으로의 계획에 관해...

🌟 **벌써 소켓 통신 성공** 🌟
- 조금 더 디테일한 workflow가 필요한 것 같아요.
    - 목요일날 정하기.
    - 내일 Skeleton UI 만들기.
- 방에 채팅을 어떻게 가져올 것인가?
    - `seeRoomById`로 message 가져오기? => depth가 깊어져서 실패... => 공부중😭
    - 해당 룸의 모든 채팅 기록을 볼 수 있는 API 추가하기?  => 성공...
- Frontend 계획에 관해
    - 환경 설정은 다 같이 꼼꼼하게(목요일에!)
    - Component 설계하기(이것도 목요일) 목요일 = ☠
