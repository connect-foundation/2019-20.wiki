# 브랜치 종류

- `master`
- `[API-SERVER-NAME]-api/master`
- `[API-SERVER-NAME]-api/[FEATURE-NAME]`
- `[WEB-APP_NAME]-web/master`
- `[WEB-APP_NAME]-web/[FEATURE-NAME]`

# 브랜치 설명

## `master`

중심이 되는 브랜치 입니다. 

`[API-SERVER-NAME]-api/master` 혹은 `[WEB-APP_NAME]-web/master` 브랜치가 갱신되면, `master` 브랜치로 merge 됩니다.

이 브랜치를 통하여 전체 프로젝트와, 모든 commit log를 한눈에 파악할 수 있습니다.

> 🙅‍♂️ `master` 브랜치로 직접 push를 하면 안됩니다.


## `[API-SERVER-NAME]-api/**`

프로젝트에서는 여러개의 api server를 갖을 수 있고, 각각의 api server는 고유의 브랜치를 갖습니다. 이를 표현하기 위해 `[API-SERVER-NAME]-api/**` 의 형태를 갖습니다. 

`/` 앞의 문자열은, 이 브랜치에 해당하는 서비스(디렉토릭로 분리)를 표현합니다.

`/` 뒤의 문자열은, 현재 구현중인 기능에 대한 정보를 포함하거나 `master` 로 표현됩니다.

## `[API-SERVER-NAME]-api/master`

api server의 중심 브랜치 입니다. (주로 Express App이 개발됩니다)

`[API-SERVER-NAME]-api/[FEATURE-NAME]` 에서 개발된 모든 기능들은, `[API-SERVER-NAME]-api/master` 로 Pull Request를 우선 진행해야 합니다. 여기서 reviewer들의 approve 후에 `[API-SERVER-NAME]-api/master` 로 merge됩니다. 

> 추가적으로, hooks를 통해 자동으로 `[API-SERVER-NAME]-api/master` 에서 `master` 로 merge 됩니다.

> 🙅‍♂️ `[API-SERVER-NAME]-api/master` 브랜치로 직접 push를 하면 안됩니다.

## `[API-SERVER-NAME]-api/[FEATURE-NAME]`

기능이 개발되는 브랜치 입니다.

사용자는 직관적인 FEATURE-NAME 을 작성하여 브랜치를 나눠야 하며, 이 브랜치명을 통하여 현재 진행하는 기능에 대한 이해가 가능해야 합니다.

기능 개발 완료 후에는 `[API-SERVER-NAME]-api/master` 로 Pull Request를 진행합니다.

## `[WEB-APP_NAME]-web/master`

web server의 중심 브랜치 입니다. (주로 React App이 개발됩니다)

`[WEB-APP_NAME]-web/master`에서 개발된 모든 기능들은, `[WEB-APP_NAME]-web/[FEATURE-NAME]` 로 Pull Request를 우선 진행해야 합니다. 여기서 reviewer들의 approve 후에 `[WEB-APP_NAME]-web/master` 로 merge됩니다. 

> 추가적으로, hooks를 통해 자동으로 `[WEB-APP_NAME]-web/master` 에서 `master` 로 merge 됩니다.

🙅‍♂️ `[WEB-APP_NAME]-web/master` 브랜치로 직접 push를 하면 안됩니다.

## `[WEB-APP_NAME]-web/[FEATURE-NAME]`

기능이 개발되는 브랜치 입니다.

사용자는 직관적인 FEATURE-NAME 을 작성하여 브랜치를 나눠야 하며, 이 브랜치명을 통하여 현재 진행하는 기능에 대한 이해가 가능해야 합니다.

기능 개발 완료 후에는 `[WEB-APP_NAME]-web/master` 로 Pull Request를 진행합니다.