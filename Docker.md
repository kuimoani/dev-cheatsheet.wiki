# Docker Cheat Sheet
도커에서 자주 쓰이는 명령어들

- 도커는 root 권한이 필요하므로 sudo를 사용하거나 현재 계정을 도커 그룹에 포함하여 사용
```bash
$ sudo usermod -aG docker ${USER}
$ sudo service docker restart
```

## For images
| Command | Description |
| :------------ | :------------ |
| `$ docker search ubuntu` | 도커 이미지 검색하기 |
| `$ docker pull ubuntu:latest` | 도커 이미지 가져오기 (tag 없으면 latest로 가져옴) |
| `$ docker rmi ubuntu:latest` | 도커 이미지 삭제하기 (tag 없으면 모든 버전 삭제) |
| `$ docker images` | 설치된 도커 이미지 목록 |


## For containers

| Command | Description |
| :------------ | :------------ |
| `$ docker ps -a`| 도커 컨테이너 목록<br>_-a all_ |
| `$ docker logs mycontainername` | 컨테이너의 최근 로그 보기 |
| `$ docker run -i -t --name mycontainername ubuntu /bin/bash` | 도커 이미지 실행하여 컨테이너 생성<br>_-i interactive, -t Pseudo-tty, --name Container name, -p mapping port, -v mapping volume, -e mapping environment, -rm auto-remove after it exits the container_ |
| `$ docker start mycontainername` | 컨테이너 시작 |
| `$ docker restart mycontainername` | 컨테이너 재시작 |
| `$ docker attach mycontainername` | 컨테이너에 접속 |
| `$ exit` or Ctrl+D | bash를 종료하고 빠져나오기 (컨테이너 중지) |
| Ctrl+P -> Ctrl+Q | bash를 종료하지 않고 빠져나오기 (컨테이너 중지 안함) |
| `$ docker exec mycontainername echo "Hello World"` | 작동중인 컨테이너에 명령 실행 |
| `$ docker stop mycontainername ` | 컨테이너 중지 |
| `$ docker rm mycontainername ` | 컨테이너 삭제 |
| `$ docker commit mycontainername newimagename` | 현재 컨테이너를 이미지로 생성 |


## Dockerfile
```
FROM ubuntu:latest
MAINTAINER kuimoani <kuimoani@gmail.com>

RUN apt-get update
RUN apt-get install -y nginx
RUN echo "\ndaemon off;" >> /etc/nginx/nginx.conf
RUN chown -R www-data:www-data /var/lib/nginx

VOLUME ["/data", "/etc/nginx/site-enabled", "/var/log/nginx"]

WORKDIR /etc/nginx

CMD ["nginx"]

EXPOSE 80
EXPOSE 443
```
- `$ docker build --tag myimage:0.1 .` Dockerfile로 이미지 생성
- `$ docker run --name mycontainer -d -p 80:80 -v /root/data:/data myimage:0.1` 이미지 실행 _-d background run, -p port mapping (host:guest), -v volumn mapping (host:guest)_

## Miscellaneous

| Command | Description |
| :------------ | :------------ |
| `$ docker run -it --rm --privileged --pid=host justincormack/nsenter1` | Windows의 Docker machine (Linux on Hyper-V)에 콘솔 연결하기 |
| `$ docker info` | 도커 정보 출력하기 |
| `$ docker exec -it  mycontainername /bin/bash` | 현재 실행중인 컨테이너에 bash 연결하기 |
| `$ docker run -i -t --name mycontainername -p 8888:8888 -v %cd%/notebooks:/opt/notebooks continuumio/miniconda3 /bin/bash` | Windows prompt에서 %cd%를 사용하여 호스트 디렉토리를 마운트 할 수 있음(리눅스는 pwd 등 사용) |

## TIp & Troubleshooting
- cpu 또는 vmmem 메모리 소모량이 증가하여 host pc가 버벅일 경우
  - [WSL 2 consumes massive amounts of RAM and doesn't return it](https://github.com/microsoft/WSL/issues/4166)
  - %USERPROFILE%\.wslconfig 를 편집하여 memory나 process 수를 제한
- wsl 또는 docker 이미지로 인해 C드라이브가 부족할 경우
  - wsl distro를 모두 export하고 shutdown 한 후
  - D드라이브에 복사 한 후 import, 재시작
- export된 docker 컨테이너를 wsl의 distro로 import하여 사용 가능

