# WEEK3 DAY1 회의록
> 11.30(월) 2:30 ~ 7:00

## Part별 회의

## 🕸 Web 개별 회의

- **Component 설계**
    - Home
        - Profile, Button, footer로 분리
        - Button과 Icon은 재사용가능한 component
    - Room
        - Header
        - Chatting List
            - Chatting Row
        - Input(채팅 메시지 입력)
        - Hamburger🍔 
    - Icon은 따로 한 파일에 모아서 보관

- **유저 시나리오**
    - 메인
        - 프로필
            - 랜덤 아바타 선택
            - 닉네임 설정
            - 언어 설정
        - 설정한 프로필로 대화방 생성 또는 입장
    - 채팅방
        - 대화상대 hamburger바 toggle
        - 방번호 복사 버튼 클릭 -> 팝업 메시지
        - 마이크 버튼 클릭 시 음성 입력 활성화
        - (선택) 입력한 채팅 번역 미리보기
