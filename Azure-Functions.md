# Azure Functions Cheat Sheet
애저 펑션에서 자주 쓰이는 명령어들
> 참고: https://docs.microsoft.com/ko-kr/azure/azure-functions/ 

## Azure CLI
- Azure Functions Core Tools, Azure CLI 설치 필요

| Command | Description |
| :------------ | :------------ |
| `> npm install -g azure-functions-core-tools` | Azure Functions Core Tools 설치 |
| `> func init MyFunctionProj` | Func app project를 local에 생성 |
| `> func new` | Trigger 생성 |
| `> func host start --build` | local에서 펑션 실행 (--build: C#일 경우 컴파일, JS일 경우 불필요) |
| `> func azure functionapp publish <APP_NAME>` | 배포 |
| `> func azure functionapp fetch-app-settings <FunctionAppName>` | 기존 펑션에서 모든 설정값을 다운로드 |
| `> func azure storage fetch-connection-string <StorageAccountName>` | StorageAccount의 ConnectionString 가져오기 |
| `> func azure functionapp logstream <FunctionAppName>` | Streaming log 수신 (--browser 옵션 추가시 브라우저에서 Live metric stream 열람 가능) |
