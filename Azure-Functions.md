# Azure Functions Cheat Sheet
애저 펑션 개발시 필요한 자료 및 자주 쓰이는 명령어들 정리
> 개요: https://docs.microsoft.com/ko-kr/azure/azure-functions/

## Azure Function Local 개발환경
- VSCode, VS2019, CLI, Maven (언어에 따라 다르지만 일반적으로는 VSCode를 추천합니다.) [참고](https://docs.microsoft.com/en-us/azure/azure-functions/functions-develop-local)
- 준비물: Node.js, .NET Core SDK, Azure Functions Core Tools, Azure CLI 설치 필요
- host.json 구조: https://docs.microsoft.com/en-us/azure/azure-functions/functions-host-json
- local.settings.json 구조: https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local#local-settings-file
- 사용가능한 Appsetting 모음 (바인딩 종류에 따라 더 있음): https://docs.microsoft.com/en-us/azure/azure-functions/functions-app-settings
- 지원가능한 Binding 종류: https://docs.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings#supported-bindings

## Azure CLI
> 참고: https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function-azure-cli

| Command | Description |
| :------------ | :------------ |
| `> npm install -g azure-functions-core-tools` | Azure Functions Core Tools 설치 (Ubuntu에서는 apt-get 으로 설치) |
| `> func init MyFunctionProj` | Func app project를 local에 생성 |
| `> func new` | Trigger 생성 |
| `> func host start --build` | local에서 펑션 실행 (--build: C#일 경우 컴파일, JS일 경우 불필요) (2.x에서는 host 생략가능) |
| `> func azure functionapp fetch-app-settings <FunctionAppName>` | 기존 펑션에서 모든 설정값을 다운로드 |
| `> func azure storage fetch-connection-string <StorageAccountName>` | StorageAccount의 ConnectionString 가져오기 |
| `> func azure functionapp publish <APP_NAME>` | 배포 (--publish-local-settings or -i: local.settings.json의 값을 Azure로 셋팅(이미 값이 있을 경우 덮어쓸 것인지 물어봄)) [참고](https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local#publish)|
| `> func azure functionapp logstream <FunctionAppName>` | Streaming log 수신 (--browser 옵션 추가시 브라우저에서 Live metric stream 열람 가능) |

## Java & Maven으로 사용하기
> 참고: https://docs.microsoft.com/ko-kr/azure/azure-functions/functions-create-first-java-maven

| Command | Description |
| :------------ | :------------ |
| `> mvn archetype:generate -DarchetypeGroupId=com.microsoft.azure -DarchetypeArtifactId=azure-functions-archetype` | 새 Functions 프로젝트 생성 |
| `> mvn clean package azure-functions:run` | 로컬에서 실행 |
| `> mvn azure-functions:deploy` | 배포 |

