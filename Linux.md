# Linux bash Cheat Sheet

참고: http://pyrasis.com/book/DockerForTheReallyImpatient/Chapter04

## 스크립팅 관련
| Command  | Description  |
| :------------ | :------------ |
| `$ chroot` | ... |
| `$ nohup` | ... |
| `$ CMD \| more` | CMD의 출력결과를 페이지 단위로 끊어서 출력 |
| `$ sed "s/test/TEST/g" test.txt` | test.txt에서 문자열 test를 TEST로 변경<br>_s substitute, g global_ |
| `# this is comment ` | 주석 |
| `$ export MYVAR=myvalue` | 환경변수 설정 (current bash process scope?, 재시작하면 사라짐?) |
| `$HOME/.bashrc` | user scope 환경변수 설정 가능(재시작 유지) |
| `/etc/environment` | system scopre 환경변수 설정 가능(재시작 유지, PATH설정된 곳)|
| `$ hello="Hello World"`<br>`$ echo $hello` | 변수 설정<br>변수 사용 |
| `$ ls -all | grep test` | 앞 명령의 출력을 파이프로 뒤 명령의 입력으로 넘김 |
| `$ ls && ls` | 한 줄에서 여러 명령어 실행(앞 명령에 에러없으면 뒷 명령 실행) |
| `$ ls; ls` | 한 줄에서 여러 명령어 실행(앞 명령에 에러 있건 없건 뒷 명령 실행) |
| `$ echo "문자열 $USER"`<br>`문자열 kuimoani` | 변수 파싱 문자열 |
| `$ echo '문자열 $USER'`<br>`문자열 $USER` | 변수 파싱 안하는 문자열 |
| \`명령어\`| 명령어 실행 결과를 변수화 하여 넘김 |
| $(명령어) | \`명령어\`와 동일함 |


## 시스템 정보 관련
| Command  | Description  |
| :------------ | :------------ |
| `$ cat /proc/cpuinfo` | CPU 사양 확인 |
| `$ df -h` | 디스크 용량 출력(-h: byte를 읽기 쉽게 giga/mega 단위로 출력) |
| `$ du -h` | 폴더, 파일 용량 출력(-h: byte를 읽기 쉽게 giga/mega 단위로 출력)|
| `$ free -h` | 메모리 용량 출력(-h: byte를 읽기 쉽게 giga/mega 단위로 출력)|
| `$ uname -a` | 시스템 정보(커널, 서버이름, x86/x64 여부) 확인 |


