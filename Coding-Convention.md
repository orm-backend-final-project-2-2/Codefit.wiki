코딩 컨벤션입니다. 여기 정의된 규칙을 따라 코드를 작성하시면 됩니다.

## python

https://yosseulsin-job.github.io/Google-Python-Style-Guide-kor/#s1.1
의 내용을 바탕으로 하여 코드를 작성하세요.

## Git

### 커밋 컨벤션

커밋의 가장 처음은 해당 커밋의 성격을 가장 잘 나타낼 수 있는 [Gitmoji](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-Gitmoji-%EC%82%AC%EC%9A%A9%EB%B2%95-Gitmoji-cli)🚚로 시작합니다.

ex)✨(blog): Create post model

gitmoji로 작업의 성질을 나타낸 후, 변경이 일어난 범위를 적고, 한 문장으로 나타낼 수 있는 요약을 씁니다.

그 아래 한 칸을 띈 후, 해당 커밋에 대한 자세한 설명을 적습니다.
ex)Create Post model in blog app
- add title
- add content
- add image

마지막으로 한 칸을 띈 뒤에 이슈를 조작하는 문장을 적습니다.

ex)closes #1 #2 fixes #3 #4

fix = 버그 이슈를 해결할 때 사용합니다.
resolve = 문제를 해결할 때 사용합니다.
close = 단순히 이슈를 닫을 때 사용합니다.

기능은 모두 동일하지만 의미를 담아 작성해주세요.
```
✨(blog): Create post model

Create Post model in blog app
- add title
- add content
- add image

closes #1 #2 fixes #3 #4
```
### 브런치 관리 전략

![image](https://github.com/orm-backend-final-project-2-2/final-project-server/assets/118428615/16927ca4-7eb4-4082-bc97-4374fea777b4)

Git Flow를 따라가지만 배포에 있어서만 조금 변경하여 사용할 예정입니다.

기본적으로 main과 develop 브런치에 지속적으로 다른 브런치들이 통합되는 흐름입니다.

#### main
main 브런치입니다.
일정 진도를 만족한 develop branch는 이 main 브런치에 통합됩니다.
배포 시에 release 브런치를 만들어 배포를 위한 작업을 하고, 작업이 끝난 뒤에는 main에 브런치를 병합합니다.

#### develop
develop는 개발 브런치입니다.
새로운 기능이 여러 feature 브런치에서 개발된 후, 검증을 거치면 develop에 통합됩니다.

#### feature
feature 브런치는 특정 기능에 대한 브런치입니다.
develop 브런치에서 필요에 따라 분기하며, 예상 기능 명을 포함해 feature-기능 명 의 형태로 만들어주세요
기능 개발이 끝나면 develop 브런치로의 pull&request를 작성해주세요.
풀 리퀘스트 생성시 통합 테스트를 진행합니다.
코드 리뷰 & approve, 테스트 통과를 만족한 후에 merge합니다.

#### release
배포가 필요한 시점에 main 브런치에서 release-버전명으로 분기합니다.!
배포를 위한 준비가 끝나면 main으로 병합되고, 병합 전에 테스트를 통과한다면 Github Actions에서 설정된 자동 배포 스크립트를 동작시킵니다.

#### hotfix
main branch에서 오류가 발생했을 시 분기합니다.
먼저 확인된 에러에 대한 이슈를 작성한 후, hotfix-#이슈 브런치를 생성합니다.
hotfix 브런치에서 오류를 해결한 후에는 main 브런치에 우선 병합하고, develop 브런치로도 병합합니다.

### Gitignore

.gitignore 파일은 필요없는 파일이 저장소에 추가되는것을 막습니다.

[gitignore.io](https://www.toptal.com/developers/gitignore)에서 필요한 gitignore를 사용하되, 특별히 필요한 사항이 있다면 이후에 추가합니다.
