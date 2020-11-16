# git branch 전략

#### git flow 적용
```
- master : 최종 버전 브랜치
- hotfix : master에서 급한 버그를 수정 하는 브랜치
- release : 배포 전 ios & web merge 및 버그 수정 브랜치
- ios_develop : iOS develop 브랜치
- web_develop : WEB develop 브랜치
- feature/이슈번호 : issue 단위 브랜치
```

- issue 별로 feature 브랜치 생성 후 작업
- issue 별로 작업 완료한 feature 브랜치 develop 브랜치로 PR
    - 웹은 웹끼리, 앱은 앱끼리 확인(Review & comment) 후 Merge
    - 멘토님들의 Review가 있다면, Review 수정 후 Merge
- 목요일 코드프리징 후 develop 브랜치 release 브랜치로 merge
- 버그 모두 수정 후 금요일 12:00 이전까지 master 브랜치 merge (Tag)
- master에서 버그가 발견된다면 hotfix 에서 수정 후 다시 master merge

<img src="https://i.imgur.com/bg0j9OX.png" width="500" height="600"> <br>
(출처 : [우아한형제들 기술 블로그](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html))