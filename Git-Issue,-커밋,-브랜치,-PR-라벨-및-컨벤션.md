# 🏷️ Label

---

라벨은 issue, commit, PR 등에 붙여서 속성을 부여하고 작업을 카테고리화 할 수 있게 합니다.

`✨feat` : 새 기능 추가

`🐞bug` : 버그 수정

`🔧refactor` : 리팩토링

`✅test` : 테스트

`🌐infra` : 인프라

`⚙️chore` : 설정 변경

`📝docs` : 문서 작업

`🩹fix`: 간단한 코드 수정


# 💬 Commit

---

작업내용을 커밋 할때에는 `label`: `message`  형태로 남긴다.

- `"feat: flow 생성 기능 개발"`
- `"refactor: flow 삭제 로직 수정"`


# 🎋 Branch

---

## `main` : 배포 브랜치

main 브랜치는 배포버전 브랜치로 개발할때는 **절대 푸시하지 않는다.**

develop에서 완성된 버전만을 올리는 용으로 다같이 합의하에 올리는 것을 원칙으로 한다.

## `develop` : 개발 통합 브랜치 (default)

브랜치로 새로운 브랜치를 생성하거나 PR 을 생성할때 이 브랜치를 기준으로 한다.

되도록이면 직접 푸시하지 않는 것을 원칙으로 한다.

## `custom 브랜치` : 개인이 작업할 브랜치

자유롭게 생성 및 수정 삭제가 가능하고 네이밍 규칙은 아래처럼 한다.

- `이슈번호-라벨-작업-내용`
- `20-feat-플로우-생성-로직-작성`


# 🚀 PR

---

## PR 컨벤션

- 제목은 `lable` : `message` 형태로 한다.
- 내용은 PR 템플릿에 맞춰 상세히 작성한다.
- 코드리뷰 이후 머지를 한다.

## `custom 브랜치` → `develop`

- custom 브랜치에서는 develop 브랜치로 PR을 해야한다.

## `develop` → `main`

- develop 브랜치에서 개발이 완료되면 main 으로 merge 한다.


# 📂 Repository

---

레포지토리는 하나로 관리한다.

최대한 코드를 분리하기 위해 각 파트별 폴더를 만들어 해당 폴더에서 작업하는 것을 원칙으로 한다.

```yaml
# repository
root
├── FE
├── BE
└── AI
```
