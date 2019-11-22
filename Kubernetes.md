# Kubernetes Cheat Sheet
쿠버네티스에서 자주 쓰이는 명령어들

참고: https://kubernetes.io/ko/docs/reference/kubectl/cheatsheet/

## For k8s
| Command | Description |
| :------------ | :------------ |
| `$ kubectl config view` | kubeconfig 값 출력 |
| `$ kubectl cluster-info` | 마스터 및 서비스 주소 출력 |
| `$ kubectl get all/pod/svc/deploy/rc` | 전체/Pod/Service/Deployment/ReplicaSet 목록 보기 |
| `$ kubectl describe pod [podname]` | Pod정보 상세보기(오류발생시 오류메세지 상세확인) |
| `$ kubectl describe node [nodename]` | Node정보 상세보기 |
| `$ kubectl logs -f [podname]` | 실시간으로 파드 로그 출력(stdout) |
| `$ kubectl run -i --tty busybox --image=busybox -- sh` | 대화형 셸로 파드를 실행 |
| `$ kubectl attach [podname] -i` | 실행중인 컨테이너에 연결 |
| `$ kubectl port-forward [podname] 5000:6000` | 로컬 머신의 5000번 포트를 리스닝하고, podname의 6000번 포트로 전달 |
| `$ kubectl exec [podname] -- ls` | 기존 파드에서 명령 실행(한 개 컨테이너 경우) |
| `$ kubectl top pod [podname] --containers` | 특정 파드와 해당 컨테이너에 대한 메트릭 표시 |


## For Helm v2

참고: https://v2.helm.sh/docs/helm/

| Command | Description |
| :------------ | :------------ |
| `$ helm init --client-only`| 헬름 클라이언트만 설치 |
| `$ helm init --upgrade` | 틸러 업그레이드 |
| `$ helm ls/list` | 릴리즈 목록(--all: 삭제 릴리즈도 출력) |
| `$ helm get values [release name] --all` | 해당 릴리즈의 설정값 출력 |
| `$ helm install [release name] [helm chart path] --set aaa=bbb,bbb=ccc` | 릴리즈 설치 |
| `$ helm upgrade [release name] [helm chart path] --set aaa=bbb,bbb=ccc --reuse-values` | 릴리즈 업그레이드 |
| `$ helm status [release name]` | 릴리즈 상태 보기 |
| `$ helm history [release name]` | 릴리즈 히스토리 보기 |
| `$ helm delete [release name]` | 릴리즈 삭제(--purge: 설정값 까지 전부 삭제) |


## For AKS

| Command | Description |
| :------------ | :------------ |
| `$ az aks get-credentials -g [resource group name] -n [aks name]`| aks 접속권한을 가져와 kubeconfig에 병합 |



## Miscellaneous

| Command | Description |
| :------------ | :------------ |
| `$ watch -n 1 kubectl get pod` | Pod 상태 1초 마다 갱신하기(Pod가 변경되는 과정을 이해하기 쉬움) |