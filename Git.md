# Git Cheat Sheet
Git에서 자주 쓰이는 명령어들

- 참고: https://medium.com/@pks2974/%EC%9E%90%EC%A3%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EA%B8%B0%EC%B4%88-git-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%A0%95%EB%A6%AC%ED%95%98%EA%B8%B0-533b3689db81
- GitHub git cheat sheet: https://education.github.com/git-cheat-sheet-education.pdf
- GitHub git cheat sheet: https://training.github.com/downloads/github-git-cheat-sheet/
- GitLab git cheat sheet: https://about.gitlab.com/images/press/git-cheat-sheet.pdf
- Git graph를 보면서 공부하기: https://git-school.github.io/visualizing-git/


## For Config/Init
| Command | Description |
| :------------ | :------------ |
| `$ git config --global --list` | 글로벌 설정값 보기(`$ cat ~/.gitconfig` 또는 `> type %USERPROFILE%\.gitconfig` 와 동일) |
| `$ git config --global user.name "my name"` | 기본 이름 설정(git 설치 후 필수 설정값) |
| `$ git config --global user.email "name@myemail.com"` | 기본 이메일 설정(git 설치 후 필수 설정값) |
| `$ git config --global credential.helper store` | git credential 정보를 ~/git-credentials에 저장(Windows는 manager 사용) |
| `$ git init [repo name]` | 로컬 레포지토리 생성하기 |
| `$ git clone [repo url] .` | 원격 레포지토리를 로컬로 복제하기 |
| `$ git remote -v` | remote 저장소 보기 |
| `$ git remote add origin [url]` | origin url 등록하기 |

## For branch
| Command | Description |
| :------------ | :------------ |
| `$ git branch` | 로컬 브랜치 목록 보기(-r:원격 브랜치 보기, -a:로컬/원격 브랜치 보기) |
| `$ git branch [new branch name]` | 새 브랜치 생성하기 |
| `$ git checkout [branch name]` | 다른 브랜치 체크아웃하기(-b: 체크아웃 전에 새 브랜치 생성) |
| `$ git branch -d [branch name]` | 브랜치 삭제하기 |
| `$ git merge [from branch name]` | from branch를 current branch로 머지하기 |
| `$ git branch -m [new branch name]` | 현재 브랜치를 새 브랜치 이름으로 변경 |

## For changes
| Command | Description |
| :------------ | :------------ |
| `$ git status` | 변경된 파일 목록 보기 |
| `$ git log -2` | 최근 2개의 commit log 보기 |
| `$ git add .` | 변경된 파일 모두 stage에 저장 |
| `$ git commit -m "comment"` | stage에 저장된 변경내역을 커밋 |


## For Sync
| Command | Description |
| :------------ | :------------ |
| `$ git pull origin` | origin에서 최신 변경내역을 가져온 후, 현재 브랜치에 머지 |
| `$ git push origin [local branch]` | local branch를 remote로 푸시 |

## For Revert
| Command | Description |
| :------------ | :------------ |
| `$ git reset` | working dir의 변경사항은 유지하고 stage를 리셋한다 |
| `$ git reset --hard` | working dir와 stage의 변경사항을 모두 리셋한다 |
| `$ git revert [commit sha]` | 해당 커밋의 변경사항을 복구 후 새로운 커밋을 생성한다 |

## For Rebase
| Command | Description |
| :------------ | :------------ |
| `$ git rebase [from branch]` | from branch를 기준으로 현재 브랜치를 리베이스한다 |
| `$ git rebase --continue` | 리베이스 커밋 |
| `$ git rebase --skip` | 리베이스 스킵 |
| `$ git rebase --abort` | 리베이스 취소 |


## For stash
| Command | Description |
| :------------ | :------------ |
| `$ git stash list` | 현재 stash 목록 보기 |
| `$ git stash` | 현재의 working dir의 모든 Changes를 stash로 푸쉬하고, 기존 Changes는 사라짐 |
| `$ git stash pop` | 저장된 stash를 현재의 working dir에 반영하고, stash 삭제 |
| `$ git stash drop` | stash 삭제 |

## Miscellaneous

- bash에 git branch name 출력하기 (아래 코드 추가 후 bash 재실행)
  ```bash
  $ vi ~/.bashrc
  ## Add below script
  parse_git_branch() {
  	git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
  }
  export PS1="\u@\h \[\e[32m\]\w \[\e[91m\]\$(parse_git_branch)\[\e[00m\]$ "
  ```

- ssh public key 얻기
  - `> type %USERPROFILE%\.ssh\id_rsa.pub` Windows용
  - `$ cat ~/.ssh/id_rsa.pub` Linux용

- ssh private/public key 생성 (Windows/Linux 동일)
  - `$ ssh-keygen` 자동 로그인 하려면 passphrase 에서 Enter 입력

- ssh key를 windows와 wsl에서 함께 사용하기
  - 참고: https://devblogs.microsoft.com/commandline/sharing-ssh-keys-between-windows-and-wsl-2/
  - symbolic link 방법 등등 해봤으나 권한 문제로 불가함(가능하다는 글도 있으나 곧 보안패치로 막히는 등 정상적인 방법은 아님, .ssh 폴더를 복사하거나 sshconfig의 IdentityFile 경로를 windows의 경로로 바꾸는 방식이 가장 안전할 듯)
  - Git Windows 에서 git credential manager 를 사용하는 방법이 더 편리하고 안전함
    - `wsl$ git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager-core.exe"`

- CRLF 개행문자 차이 해결하기
  - 참고: https://www.lesstif.com/gitbook/git-crlf-20776404.html
  - 방법1: autocrlf 사용
    - Windows: `$ git config --global core.autocrlf true` 저장소에서 가져올때 LF->CRLF 변환, 저장소로 보낼 때 CRLF->LF 변환
    - Linux: `$ git config --global core.autocrlf input` LF만 사용
  - 방법2: .gitattributes 사용
    - `*        text=auto` 모든 파일을 LF로 사용

- Azure Repos 에서 PAT 로그인을 매 번 입력해야 하는 경우
  - Windows: git-scm 설치시 Git Credential Manager 설치
  - Linux: `$ git config --global credential.helper store`
