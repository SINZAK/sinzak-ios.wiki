## 작업 규칙

- 작업을 시작하기 전에 issue 생성합니다
- 하나의 issue는 되도록 하나의 commit으로 처리합니다.
- commit graph는 최대한 단순하게 가져갑니다.
- 서로 공유하는 브랜치의 커밋 그래프는 함부로 변경하지 않습니다.
- 1명 이상의 리뷰어에게 리뷰를 받습니다.
- 자신의 Pull Request는 스스로 merge합니다.

<br>

## Branch 규칙

> Git-Flow를 사용하고있습니다. - [참고🔗](https://techblog.woowahan.com/2553/)

### Branch 종류
> main, develop 는 항상 유지 <br>
> feature, release, hotfix 는 일정 기간 유지

- main: 제품으로 출시될 수 있는 branch
- develop: 다음 출시 버전을 개발하는 branch
- feature: 기능을 개발하는 branch
- release: 이번 출시 버전을 준비하는 branch
- hotfix: 출시 버전에서 발생한 버그를 수정 하는 branch


