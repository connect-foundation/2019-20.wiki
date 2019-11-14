### 우리의 규칙

**[코드를 커밋하기 이전에]**

1. Linter, Formatter 의 규칙을 따랐는가
2. master, 나 기타 push 하면 안되는 브랜치에서 commit을 하고 있지는 않은가
3. test를 모두 성공 하였는가

**[커밋 메세지를 작성 할 때]**

1. commit log를 규칙에 맞춰 작성하였는가

### 우리의 규칙 시나리오

1. api와 client app은 폴더로 분리되어 있다
2. api와 client app은 각각의 package를 갖는다
3. api와 client app은 각각의 linter와 formatter를 갖는다
4. api와 client app은 각각의 test 코드를 갖는다
5. husky는 root에만 설치되어 있다
6. 중앙의 husky는 각각의 api와 client app에 존재하는 linter, formatter, 그리고 test를 검증한다
7. commit lint는 root에만 설치되어 있다
8. 중앙의 husky는 commit lint를 검증한다
9. 중앙의 husky는 모든 lint의 검증시에 변화된 부분만을 확인한다(`lint-staged`)
10. 중앙의 husky는 브랜치의 명에 `master` 라는 이름의 포함 여부를 확인하고, 존재하면 커밋이 되지 않는다

---
### 설치 라이브러리 요약

### husky

git 의 hooks에 연결되어 특정 이벤트를 실행하도록 도움을 주는 라이브러리

### commitlint

commit log에 대한 lint를 확인하는 장치

다음과 같은 패턴을 따르는 규칙을 만들어 준다

```
    type(scope?): subject  #scope is optional
```

링크 1: [https://github.com/conventional-changelog/commitlint](https://github.com/conventional-changelog/commitlint)

링크 2: [https://commitlint.js.org/#/guides-local-setup](https://commitlint.js.org/#/guides-local-setup)

---
### 규칙 및 사용법

**브랜치 명 규칙**

- 브랜치명에는 `master` 를 포함해선 안된다

**커밋 메시지 규칙**

- 다음과 같은 형태를 따르는 메세지를 작성해야 한다.
  - `type(scope?): subject  #scope is optional`
- 메세지의 형태는 [angular 컨벤션에서 파생된 규칙](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional#type-enum)을 사용한다.

**테스트 규칙**

- 각각의 api와 client app 에는 `package.json` 가 존재
- 각각의 api와 client app 에는 별도의 `test` 작업이 존재
- 각각의 `package.json` 에는 위 `test` 를 실행하기 위한 명령어가 존재
- `test` 를 실행하기 위한 명령어는 `package.json` 의 `script`에 `precommit` 키 값으로 정의되어야 함
- `"script": { "precommit" : "some logic for testing"}`
- `precommit` 에 복수의 로직이 들어가는 경우, `&&` 를 포함한다

**Linter & Formatter 규칙**

- 각각의 api와 client app 에는 `package.json` 가 존재
- 각각의 api와 client app 에는 별도의 `lint` 작업이 존재
- 각각의 `package.json` 에는 위 `lint` 를 실행하기 위한 명령어가 존재
- `lint` 를 실행하기 위한 명령어는 `package.json` 의 `script`에 `precommit` 키 값으로 정의되어야 함
- `"script": { "precommit" : "some logic for linting & formatting"}`
- `precommit` 에 복수의 로직이 들어가는 경우, `&&` 를 포함한다