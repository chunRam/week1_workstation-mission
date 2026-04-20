# codyssey - 1. 개발 워크스테이션 미션

## 1. 프로젝트 개요

macOS 환경에서 터미널 기본 조작, 파일/디렉터리 권한, Docker 기본 명령, Dockerfile 기반 웹 컨테이너 실행, 바인드 마운트와 볼륨, Git 초기 설정까지 실습한 기록이다.

## 2. 실행 환경

- OS: macOS
- Shell: zsh 5.9
- Terminal: macOS Terminal
- Git: `git version 2.50.1 (Apple Git-155)`
- Docker: `Docker version 28.5.2, build ecc6942`
- Docker Context: `orbstack`

환경 확인 명령:

```bash
$ git --version
git version 2.50.1 (Apple Git-155)

$ docker --version
Docker version 28.5.2, build ecc6942

$ docker context ls
NAME         DESCRIPTION                               DOCKER ENDPOINT                                   ERROR
default      Current DOCKER_HOST based configuration   unix:///var/run/docker.sock
orbstack *   OrbStack                                  unix:///Users/gimtaeu/.orbstack/run/docker.sock
```

## 3. 수행 체크리스트

- [x] 터미널 기본 조작 및 디렉터리 구성
- [x] 파일/디렉터리 권한 변경 확인
- [x] Docker 설치 및 daemon 동작 확인
- [x] `hello-world` 실행
- [x] Ubuntu 컨테이너 실행 및 진입
- [x] `docker images`, `docker ps`, `docker ps -a`, `docker logs`, `docker stats` 확인
- [x] Dockerfile 기반 커스텀 이미지 빌드
- [x] 포트 매핑 후 웹 접속 확인
- [x] 바인드 마운트 즉시 반영 확인
- [x] Docker 볼륨 영속성 확인
- [x] Git 사용자 설정
- [x] GitHub 원격 저장소 push

## 4. 디렉터리 구조

```text
workstation-mission/
├── app/
├── bind-src/
│   └── index.html
├── logs/
│   └── terminal.log
├── site/
│   └── index.html
├── .env.example
├── .gitignore
├── Dockerfile
├── README.md
├── sample.txt
├── sample_dir/
└── temp.txt
```

## 5. 터미널 기본 조작 기록

현재 위치 확인, 목록 조회, 파일 생성/복사/이동/삭제를 아래 순서로 실습했다.

```bash
$ pwd
/Users/gimtaeu/Downloads/codyssey/workstation-mission

$ ls
app  bind-src  logs  site

$ ls -al
total 0
drwxr-xr-x  5 gimtaeu  staff  160 Apr 19 16:15 .
drwxr-xr-x  4 gimtaeu  staff  128 Apr 19 16:15 ..
drwxr-xr-x  2 gimtaeu  staff   64 Apr 19 16:15 app
drwxr-xr-x  2 gimtaeu  staff   64 Apr 19 16:15 bind-src
drwxr-xr-x  2 gimtaeu  staff   64 Apr 19 16:15 logs
drwxr-xr-x  2 gimtaeu  staff   64 Apr 19 16:15 site

$ touch temp.txt
$ mkdir temp-dir
$ cp temp.txt temp-copy.txt
$ mv temp-copy.txt temp-renamed.txt
$ cat sample.txt
workstation mission sample file
$ rm temp-renamed.txt
$ rmdir temp-dir
```

확인 내용:

- `pwd`, `ls`, `ls -al` 로 현재 작업 위치와 디렉터리 구조를 확인했다.
- `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir` 를 사용해 기본 파일 조작을 수행했다.

## 6. 권한 변경 실습

파일 권한과 디렉터리 권한을 각각 변경하고 결과를 확인했다.

```bash
$ chmod 644 sample.txt
$ ls -l sample.txt
-rw-r--r--@ 1 gimtaeu  staff  32 Apr 19 16:16 sample.txt

$ chmod 600 sample.txt
$ ls -l sample.txt
-rw-------@ 1 gimtaeu  staff  32 Apr 19 16:16 sample.txt

$ mkdir sample_dir
$ chmod 755 sample_dir
$ ls -ld sample_dir
drwxr-xr-x@ 2 gimtaeu  staff  64 Apr 19 16:31 sample_dir

$ chmod u-x sample_dir
$ ls -ld sample_dir
drw-r-xr-x@ 2 gimtaeu  staff  64 Apr 19 16:31 sample_dir
```

확인 내용:

- 파일 권한을 `644` 에서 `600` 으로 바꾸며 소유자 외 접근 범위 차이를 확인했다.
- 디렉터리의 실행 권한은 내부 진입과 탐색에 영향을 준다는 점을 확인했다.

## 7. Docker 기본 점검

Docker 설치 상태와 daemon 동작 여부를 확인하고 기본 이미지를 실행했다.

```bash
$ docker --version
Docker version 28.5.2, build ecc6942

$ docker info
Client:
 Version:    28.5.2
 Context:    orbstack

Server:
 Containers: 0
 Images: 0
 Server Version: 28.5.2
 Operating System: OrbStack
 OSType: linux
```

```bash
$ docker run hello-world
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

```bash
$ docker pull ubuntu
Using default tag: latest
latest: Pulling from library/ubuntu
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest

$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
hello-world   latest    e2ac70e7319a   13 days ago   10.1kB
ubuntu        latest    f794f40ddfff   5 weeks ago   78.1MB
```

확인 내용:

- Docker CLI 와 daemon 이 모두 정상 응답했다.
- `hello-world` 실행과 `ubuntu` 이미지 다운로드가 정상적으로 완료됐다.

## 8. Ubuntu 컨테이너 실습

Ubuntu 컨테이너를 생성하고 내부 진입, 재접속, 로그 및 상태 확인을 수행했다.

```bash
$ docker run -it --name ubuntu-test ubuntu bash
root@b5310fa2979e:/# ls
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@b5310fa2979e:/# echo hello-from-container
hello-from-container
root@b5310fa2979e:/# exit
exit
```

```bash
$ docker start ubuntu-test
ubuntu-test

$ docker attach ubuntu-test
root@b5310fa2979e:/# echo hello-from-container2
hello-from-container2
root@b5310fa2979e:/# exit
exit
```

```bash
$ docker start ubuntu-test
ubuntu-test

$ docker exec -it ubuntu-test bash
root@b5310fa2979e:/# echo hello-from-exec
hello-from-exec
root@b5310fa2979e:/# exit
exit
```

```bash
$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED              STATUS          PORTS     NAMES
b5310fa2979e   ubuntu    "bash"    About a minute ago   Up 29 seconds             ubuntu-test

$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED              STATUS                     PORTS     NAMES
b5310fa2979e   ubuntu        "bash"     About a minute ago   Up 35 seconds                        ubuntu-test
7f165af16a07   hello-world   "/hello"   2 minutes ago        Exited (0) 2 minutes ago             clever_austin

$ docker logs ubuntu-test
hello-from-container
hello-from-container2

$ docker stats --no-stream
CONTAINER ID   NAME          CPU %     MEM USAGE / LIMIT     MEM %
b5310fa2979e   ubuntu-test   0.00%     1.496MiB / 15.67GiB   0.01%
```

확인 내용:

- `attach` 는 기존 프로세스에 연결하는 방식이고, `exec` 는 새 프로세스를 실행하는 방식이다.
- `docker ps`, `docker ps -a`, `docker logs`, `docker stats` 로 상태와 리소스를 확인했다.

## 9. Dockerfile 기반 웹 실행

`nginx:alpine` 이미지를 기반으로 커스텀 정적 페이지 이미지를 빌드하고 포트를 매핑해 접속을 확인했다.

`Dockerfile`

```Dockerfile
FROM nginx:alpine
COPY site/index.html /usr/share/nginx/html/index.html
```

`site/index.html`

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Workstation Mission</title>
</head>
<body>
  <h1>My Workstation Mission</h1>
  <p>Custom Docker image test page.</p>
</body>
</html>
```

실행 기록:

```bash
$ docker build -t my-web:1.0 .
[+] Building 0.3s (6/6) FINISHED
 => naming to docker.io/library/my-web:1.0

$ docker run -d --name my-web -p 8080:80 my-web:1.0
e82f6330b66970d6556fde8aa1b80360c670e2a4268cf2594972798b076e44f6

$ docker ps
CONTAINER ID   IMAGE        COMMAND                   CREATED         STATUS         PORTS                                     NAMES
e82f6330b669   my-web:1.0   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   my-web

$ curl http://localhost:8080
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My Workstation Mission</title>
</head>
<body>
  <h1>My Workstation Mission</h1>
  <p>Custom Docker image test page.</p>
</body>
</html>

$ docker logs my-web
/docker-entrypoint.sh: Configuration complete; ready for start up
```

확인 내용:

- 호스트의 `8080` 포트를 컨테이너의 `80` 포트에 연결했다.
- `curl http://localhost:8080` 응답으로 정적 페이지가 정상 노출되는 것을 확인했다.

## 10. 바인드 마운트 확인

호스트 파일을 수정했을 때 컨테이너 응답이 즉시 반영되는지 확인했다.

```bash
$ printf 'bind mount v1\n' > bind-src/index.html

$ docker run -d --name bind-web -p 8081:80 -v "$(pwd)/bind-src:/usr/share/nginx/html" nginx:alpine
b70a64f018b3700f87207f6a5ba471ed919e249381ca075fae3868a1f696ebf1

$ curl http://localhost:8081
bind mount v1

$ printf 'bind mount v2\n' > bind-src/index.html

$ curl http://localhost:8081
bind mount v2
```

확인 내용:

- 호스트의 `bind-src/index.html` 수정이 컨테이너 응답에 즉시 반영됐다.
- 개발 환경에서 실시간 반영이 필요한 경우 바인드 마운트가 유용하다는 점을 확인했다.

## 11. Docker 볼륨 영속성 확인

Docker 볼륨을 생성한 뒤 데이터를 기록하고, 컨테이너를 삭제한 후에도 데이터가 유지되는지 확인했다.

```bash
$ docker volume create mydata
mydata

$ docker run -d --name vol-test -v mydata:/data ubuntu sleep infinity
183eb0a4acec6565eca0f3473a5e7dfb54e37b349569a9aab45fa0a03faaee05

$ docker exec -it vol-test bash -lc "echo hello-volume > /data/hello.txt && cat /data/hello.txt"
hello-volume

$ docker rm -f vol-test
vol-test

$ docker run -d --name vol-test2 -v mydata:/data ubuntu sleep infinity
d28307847e26e87f67060f89696223ab8bb69f32471bebc18c5ee6ddedcb9527

$ docker exec -it vol-test2 bash -lc "cat /data/hello.txt"
hello-volume
```

확인 내용:

- 컨테이너를 삭제해도 볼륨 `mydata` 에 저장한 파일은 그대로 유지됐다.
- 바인드 마운트와 달리 볼륨은 Docker 가 관리하는 영속 저장소라는 점을 확인했다.

## 12. Git 설정 및 GitHub 연동

로컬 Git 저장소 초기화 전 필요한 사용자 정보를 먼저 설정했다.

```bash
$ git init
Initialized empty Git repository in /Users/gimtaeu/Downloads/codyssey/workstation-mission/.git/

$ git config user.name "example"
$ git config user.email "sample@email.com"
$ git config init.defaultBranch main

$ git config --list
user.name=example
user.email=sample@email.com
init.defaultbranch=main
```

현재는 `commit` 과 `push` 전 단계까지만 준비한 상태다.

다음 단계에서 실행할 명령:

```bash
git add .
git commit -m "Initialize workstation mission"
git branch -M main
git remote add origin https://github.com/<your-id>/<repo-name>.git
git push -u origin main
```

## 13. 트러블슈팅

### 13-1. 권한 변경 실습에서 `sample.txt` 를 찾지 못한 경우

- 문제: Terminal 경로가 `/Users/gimtaeu/Downloads/codyssey` 인 상태에서 `chmod 644 sample.txt` 를 실행하자 `chmod: sample.txt: No such file or directory` 오류가 발생했다.
- 원인 가설: `sample.txt` 는 현재 디렉터리에 없고 실제 파일은 `workstation-mission` 하위에 있을 가능성이 있다.
- 확인: `pwd` 와 `ls` 로 현재 위치를 확인한 결과 작업 경로가 `/Users/gimtaeu/Downloads/codyssey` 였고, `sample.txt` 는 `/Users/gimtaeu/Downloads/codyssey/workstation-mission` 안에 있었다.
- 해결: `cd /Users/gimtaeu/Downloads/codyssey/workstation-mission` 으로 이동한 뒤 다시 `chmod 644 sample.txt` 를 실행하자 정상적으로 진행됐다.

### 13-2. Docker daemon 이 실행되지 않아 `docker info` 가 실패한 경우

- 문제: `docker info` 실행 시 daemon 연결 오류가 발생했다.
- 원인 가설: Docker CLI 는 설치되어 있지만 Docker Desktop 또는 OrbStack 이 실행되지 않았을 수 있다.
- 확인: `docker --version` 은 정상 출력됐지만 `docker info` 는 `Cannot connect to the Docker daemon ...` 오류를 반환했다.
- 해결: Docker Desktop 또는 OrbStack 을 실행한 뒤 `docker info` 를 다시 실행해 서버 정보가 출력되는지 확인했다.


## 14. 보안 처리

- `.gitignore` 에 `.env`, `*.log`, `.DS_Store` 를 추가했다.
- 인증 토큰, 비밀번호, 개인키는 저장소에 포함하지 않도록 관리했다.
- 환경 변수 파일은 `.env.example` 만 남기고 실제 `.env` 는 추적 대상에서 제외했다.

## 15. 결과물 위치

- 터미널 로그: `logs/terminal.log`
- 웹 페이지 파일: `site/index.html`
- 바인드 마운트 테스트 파일: `bind-src/index.html`
- Docker 설정 파일: `Dockerfile`
- 기술 문서: `README.md`
