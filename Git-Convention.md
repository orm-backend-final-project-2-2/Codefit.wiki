# Git Convention



## Commit Message
### Header

```깃모지(범위): 커밋 제목```
Ctrl + Shift + P에서 Gitmoji를 선택 후 행동에 맞는 Gitmoji를 추가할 수 있음 

Gitmoji 예시
```
✨ : 새 기능 구현

🧪 : 실패하는 테스트 추가
✅ : 테스트 추가/업데이트 or 테스트 통과
```
범위: app_name이나 폴더를 써주세요.
`ex) docs, root, workflows...`

제목: 동사로 시작하는 영어 문장입니다.
어떤 일을 했는지 짧고 명확하게 설명하세요.
| 동사 | 행위 | 예시 |
|--|--|--|
| Add | 새 기능, 파일을 추가하였음 | Add user authentication support |
| Fix | 버그나 오류를 수정하였음 | Fix login bug |
| Update | 기존에 존재하는 코드나 문서를 업데이트하였음 | Update README with latest setup instructions |
| Remove | 불필요한 파일을 제거하였음 | Remove deprecated methods |
| Refactor | 코드를 리팩토링하였음 | Refactor user service class for clarity |
| Optimize | 성능을 최적화하였음 | Optimize image loading speed | 
| Document | 문서화 작업을 하였음 | Document the process of database migration
| Test | 테스트를 추가하거나 수정하였음 | Test new email notification system |
| Deploy | 배포와 관련된 작업을 하였음 | Deploy version 1.2 to production server |

`ex) Add failitests in LoginTestCase`

### Body

한글로 작성
커밋 메시지에 대한 부연설명이 필요하다면 작성

### Footer

이슈를 언급하고 싶을 때 아래에 #이슈 번호 를 표시

### 예시

```
🧪(app_name): Add failing test in app_name

app_name에 실패하는 테스트를 작성하였습니다.
테스트 명세
- test_login_with_wrong_password
  - 잘못된 비밀번호로 로그인 시도
  - 예상 상태 코드: 401

#12
```

## Pull & Request

본문: 풀 리퀘스트시에 어떤 부분을 수정하였고, 특별히 어떤 파일을 위주로 봐야 하는지를 기입