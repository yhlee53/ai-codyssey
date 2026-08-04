# 내 컴퓨터에 개발자용 '작업실' 꾸미기(개발 워크스테이션 구축)

## 1) 프로젝트 개요
로컬 개발 환경(터미널/권한, Docker, Git/GitHub)을 직접 세팅하고, 재현 가능한 웹 서버 컨테이너를 구성한 결과를 기록한다.

## 2) 실행 환경
- OS: macOS
- Docker 엔진: OrbStack
- Docker
- Git

## 3) 수행 체크리스트
- [ ] 터미널 기본 조작 및 폴더 구성
- [ ] 권한 변경 실습 (파일 1개 / 디렉토리 1개)
- [ ] Docker 설치/점검
- [ ] hello-world 실행
- [ ] ubuntu 컨테이너 실행 및 내부 명령 수행
- [ ] Dockerfile 빌드/실행 (커스텀 이미지)
- [ ] 포트 매핑 접속 (2회 이상)
- [ ] 바인드 마운트 반영 확인
- [ ] 볼륨 영속성 확인
- [ ] Git 설정 + GitHub/VSCode 연동

## 4) 터미널 조작 로그
```bash
$ pwd

$ mkdir -p ~/codyssey/practice
$ ls -la

```

## 5) 권한 실습
```bash
yhlee537124@c4r7s8 web % pwd
/Users/yhlee537124/codyssey/practice/web

yhlee537124@c4r7s8 web % ls -la
total 16
drwxr-xr-x   6 yhlee537124  yhlee537124   192  8  4 11:25 .
drwxr-xr-x   4 yhlee537124  yhlee537124   128  8  3 18:24 ..
drwxr-xr-x  13 yhlee537124  yhlee537124   416  8  4 11:26 .git
-rw-r--r--   1 yhlee537124  yhlee537124   122  8  3 19:38 Dockerfile
-rw-r--r--   1 yhlee537124  yhlee537124  2292  8  4 11:24 README.md
drwxr-xr-x   4 yhlee537124  yhlee537124   128  8  3 19:31 site

yhlee537124@c4r7s8 web % chmod 644 readme.md
yhlee537124@c4r7s8 web % ls -la readme.md   
-rw-r--r--  1 yhlee537124  yhlee537124  2292  8  4 11:24 readme.md

yhlee537124@c4r7s8 web % chmod 755 readme.md
yhlee537124@c4r7s8 web % ls -la readme.md   
-rwxr-xr-x  1 yhlee537124  yhlee537124  2292  8  4 11:24 readme.md
```
- r/w/x, 755, 644 설명: 소유자(owner)/그룹(group)/기타(others) 3자리
-                      r=4, w=2, x=1, -=0

## 6) Docker 설치 및 점검
```bash
$ docker --version

$ docker info

```

## 7) Docker 기본 운영
```bash

$ docker images

$ docker ps -a

$ docker logs <container_id>

$ docker stats --no-stream

```

## 8) 컨테이너 실행 실습
```bash
docker run hello-world

docker run -it ubuntu bash
### 컨테이너 내부에서
ls
echo "hello from container"
exit

docker images
docker ps -a
docker logs <container_id>
docker stats --no-stream

% docker build -t my-web:1.0 .
% docker run -d -p 8080:80 --name my-web-8080 my-web:1.0
% docker run -d -p 8081:80 --name my-web-port8081 my-web:1.0 
% docker run -d -p 8082:80 -v "$(pwd)/site":/usr/share/nginx/html --name my-web-mount my-web:1.0


yhlee537124@c4r7s8 web % docker ps               
CONTAINER ID   IMAGE        COMMAND                   CREATED        STATUS         PORTS                                     NAMES
f52dbec60b32   ubuntu       "sleep infinity"          15 hours ago   Up 4 minutes                                             vol-test2
76e39e741258   my-web:1.0   "/docker-entrypoint.…"   15 hours ago   Up 4 minutes   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   my-web-mount
44c6660b3cf8   my-web:1.0   "/docker-entrypoint.…"   15 hours ago   Up 4 minutes   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   my-web-port8081
9fdf4a12f469   my-web:1.0   "/docker-entrypoint.…"   16 hours ago   Up 3 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   my-web-8080
51842ba65cf6   ubuntu       "bash"                    17 hours ago   Up 4 minutes                                             pensive_volhard

```
- attach / exec 차이 관찰 정리:
```bash
% docker run -d --name obs-test ubuntu sleep infinity

% docker exec -it obs-test bash -lc "echo hello-from-exec"
docker ps    # obs-test 여전히 실행 중

- exec로 들어갔다 나가기 — 컨테이너 살아있는지 확인
실행 중인 컨테이너 안에 새 프로세스를 하나 추가로 띄워서 그 위에서 작업

docker attach obs-test

attach로 들어가서 Ctrl+C 눌러보기 (주의: 컨테이너 종료될 수 있음)
- 이미 실행 중인 컨테이너의 **메인 프로세스(PID 1)**에 터미널을 연결
```

## 9) 커스텀 이미지 (Dockerfile)


- 선택한 베이스: (예: nginx:alpine)
- 커스텀 포인트: (각 항목 목적 요약)
```bash
FROM nginx:alpine -- 검증된 웹 서버 베이스 이미지 사용
LABEL org.opencontainers.image.title="my-custom-nginx"  -- 이미지 식별
ENV APP_ENV=dev  -- 실행 환경 구분값을 컨테이너 내부확경변수로 주입
COPY site/ /usr/share/nginx/html/  -- 내가 만든 정적 콘텐트로 교체
```

```bash
$ docker build -t my-web:1.0 .
$ docker run -d -p 8080:80 --name my-web-8080 my-web:1.0
$ curl http://localhost:8080

```

## 10) 포트 매핑 접속 증거
```bash
% docker ps

CONTAINER ID   IMAGE        COMMAND                   CREATED          STATUS             PORTS                                     NAMES
118fd1319389   ubuntu       "sleep infinity"          35 seconds ago   Up 34 seconds                                                obs-test
f52dbec60b32   ubuntu       "sleep infinity"          16 hours ago     Up About an hour                                             vol-test2
76e39e741258   my-web:1.0   "/docker-entrypoint.…"   16 hours ago     Up About an hour   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   my-web-mount
44c6660b3cf8   my-web:1.0   "/docker-entrypoint.…"   17 hours ago     Up About an hour   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   my-web-port8081
9fdf4a12f469   my-web:1.0   "/docker-entrypoint.…"   17 hours ago     Up About an hour   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   my-web-8080
```

## 11) 바인드 마운트 & 볼륨 영속성
```bash
# 바인드 마운트 - 변경 전/후
% docker run -d -p 8082:80 -v "$(pwd)/site":/usr/share/nginx/html --name my-web-mount my-web:1.0

CONTAINER ID   IMAGE        COMMAND                   CREATED          STATUS             PORTS                                     NAMES
118fd1319389   ubuntu       "sleep infinity"          35 seconds ago   Up 34 seconds                                                obs-test
f52dbec60b32   ubuntu       "sleep infinity"          16 hours ago     Up About an hour                                             vol-test2
76e39e741258   my-web:1.0   "/docker-entrypoint.…"   16 hours ago     Up About an hour   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp   my-web-mount
44c6660b3cf8   my-web:1.0   "/docker-entrypoint.…"   17 hours ago     Up About an hour   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   my-web-port8081
9fdf4a12f469   my-web:1.0   "/docker-entrypoint.…"   17 hours ago     Up About an hour   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   my-web-8080

# 볼륨 생성/연결/검증

docker volume create mydata
docker run -d --name vol-test -v mydata:/data ubuntu sleep infinity
docker exec -it vol-test bash -lc "echo hi > /data/hello.txt && cat /data/hello.txt"
docker rm -f vol-test

docker run -d --name vol-test2 -v mydata:/data ubuntu sleep infinity
docker exec -it vol-test2 bash -lc "cat /data/hello.txt"   
# 컨테이너 삭제해도 데이터 유지됨을 증명
```

## 12) Git 설정 및 GitHub/VSCode 연동
```bash
# Git 설정

yhlee537124@c4r7s8 web % git init
/Users/yhlee537124/codyssey/practice/web/.git/ 안의 기존 깃 저장소를 다시 초기화했습니다
yhlee537124@c4r7s8 web % ls
Dockerfile	site
yhlee537124@c4r7s8 web % ls -a
.		..		.git		Dockerfile	site
yhlee537124@c4r7s8 web % git add .
yhlee537124@c4r7s8 web % git config --global user.name "yhlee53"
yhlee537124@c4r7s8 web % git config --global user.email "yhlee53@daum.net"
yhlee537124@c4r7s8 web % git status                                       
yhlee537124@c4r7s8 web % git push -u origin main --force
fatal: 'origin' does not appear to be a git repository
fatal: 리모트 저장소에서 읽을 수 없습니다

올바른 접근 권한이 있는지, 그리고 저장소가 있는지
확인하십시오.
yhlee537124@c4r7s8 web % git remote -v
yhlee537124@c4r7s8 web % git remote add origin https://github.com/yhlee53/ai-codyssey.git
yhlee537124@c4r7s8 web % git remote -v                                                   
origin	https://github.com/yhlee53/ai-codyssey.git (fetch)
origin	https://github.com/yhlee53/ai-codyssey.git (push)
yhlee537124@c4r7s8 web % git remote remove origin
yhlee537124@c4r7s8 web % git remote -v           
yhlee537124@c4r7s8 web % Add new SSH Key
Title
sshkey_codyssey
Key type

Authentication Key
Key
Begins with 'ssh-rsa', 'ecdsa-sha2-nistp256', 'ecdsa-sha2-nistp384', 'ecdsa-sha2-nistp521', 'ssh-ed25519', 'sk-ecdsa-sha2-nistp256@openssh.com', or 'sk-ssh-ed25519@openssh.com'

# Git 설정 SSH KEY 생성
yhlee537124@c4r7s8 web % ssh-keygen -t ed25519 -C "yhlee53@daum.net"         
Generating public/private ed25519 key pair.
Enter file in which to save the key (/Users/yhlee537124/.ssh/id_ed25519): 
Enter passphrase for "/Users/yhlee537124/.ssh/id_ed25519" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/yhlee537124/.ssh/id_ed25519
Your public key has been saved in /Users/yhlee537124/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:oNWXvbPG5OjSwIlcegYDk/RfcggcXkLLKQcQMwZRyLE yhlee53@daum.net
The key's randomart image is:
+--[ED25519 256]--+
|+*O+o+=..        |
|.o.o+=.B . o     |
| E  .oX + = .    |
|     =oo.=   .   |
|    .. BS.  +    |
|      + *  = o   |
|       o o. =    |
|        ....     |
|         ..      |
+----[SHA256]-----+

% cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIF80ZEZax8k0sU2EFM9Lgny52IAvsNSr46Vc8FAEpHnD yhlee53@daum.net

# github에 key 등록

% git remote -v
% git remote add origin git@github.com:yhlee53/ai-codyssey.git
% git remote -v                                               
origin	git@github.com:yhlee53/ai-codyssey.git (fetch)
origin	git@github.com:yhlee53/ai-codyssey.git (push)
yhlee537124@c4r7s8 web % git push -u origin main --force
The authenticity of host 'github.com (20.200.245.247)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
오브젝트 나열하는 중: 5, 완료.
오브젝트 개수 세는 중: 100% (5/5), 완료.
Delta compression using up to 6 threads
오브젝트 압축하는 중: 100% (4/4), 완료.
오브젝트 쓰는 중: 100% (5/5), 586 bytes | 586.00 KiB/s, 완료.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:yhlee53/ai-codyssey.git
 + e8d3301...144bf80 main -> main (forced update)
branch 'main' set up to track 'origin/main'.

# GitHub/VSCode 연동

(GitHub 로그인/연동 스크린샷 링크 — 토큰/비밀번호 미노출)
```
![포스크린샷1](./docs/images/shot1.png)

## 13) 트러블슈팅 (2건 이상)
### 문제 1: 포트 매핑 후 브라우저 접속이 안 됨
- 문제: docker run -d -p 8080:80 --name my-web-8080 my-web:1.0 실행 후 http://localhost:8080 접속 시 "연결할 수 없음" 에러 발생
원인 가설: 컨테이너 내부 nginx가 80번 포트가 아닌 다른 포트에서 리스닝 중이거나, 컨테이너가 정상적으로 뜨지 않고 바로 종료(exit)됐을 가능성
- 확인: docker ps -a로 컨테이너 상태 확인 → Exited (1) 상태 확인. docker logs my-web-8080으로 로그 확인 → Dockerfile의 COPY site/ /usr/share/nginx/html/ 경로에서 site/ 디렉토리가 없어 빌드 컨텍스트 오류 발생한 것 확인
- 해결/대안: Dockerfile과 같은 위치에 site/index.html을 생성한 뒤 재빌드(docker build -t my-web:1.0 .) → 정상 기동 및 접속 성공

### 문제 2: 볼륨 데이터가 컨테이너 재생성 후 사라짐
- 문제: vol-test 컨테이너를 삭제하고 vol-test2로 재생성했는데 /data/hello.txt가 조회되지 않음 (cat: /data/hello.txt: No such file or directory)
- 원인 가설: docker volume create mydata로 만든 named volume이 아니라, 실수로 매번 다른 익명 볼륨(-v /data)으로 마운트했을 가능성
- 확인: docker volume ls로 확인 → mydata 볼륨과 별개로 임의 해시명의 익명 볼륨이 새로 생성되어 있는 것 발견. 실행했던 명령을 다시 보니 -v mydata:/data가 아니라 -v /data로 오타가 있었음
- 해결/대안: docker run 명령을 -v mydata:/data로 정확히 지정해 재실행 → vol-test2에서 hello.txt 내용이 정상적으로 유지되는 것 확인. 이후 docker volume ls와 docker volume inspect mydata로 마운트 경로를 매번 재확인하는 습관을 들임

## 14) 보너스 과제
### 1) Docker Compose 기초
```bash
# docker-compose.yml의 기본 구조를 학습하고, 단일 서비스를 Compose로 실행한다.

% docker compose version # 버젼확인
Docker Compose version v2.40.3

% docker compose up # 실행

# 배움 포인트: 컨테이너 실행 명령이 “문서화된 실행 설정”으로 바뀌는 이유
1. 재현성 — 누가 실행해도 같은 결과
2. 협업 — 실행 방법이 파일로 공유됨 (코드 리뷰 대상이 됨)
3. 이력 관리 — 설정 변경이 Git diff로 추적됨
```

### 2) Docker Compose 멀티 컨테이너

### 3) Compose 운영 명령어 습득
```bash
# up, down, ps, logs를 사용해 실행/종료/상태/로그를 관리한다.

docker compose up -d	  # 서비스를 백그라운드에서 실행
docker compose ps	Compose # 서비스의 현재 상태 확인
docker compose logs	    # 서비스에서 발생한 로그 확인
docker compose logs -f	# 로그를 실시간으로 계속 확인
docker compose down	    # 컨테이너와 Compose 네트워크 종료·삭제
--tail 20	              # 로그의 가장 마지막 20줄만 확인

# 배움 포인트: 운영 관점의 “상태 확인 루틴” 만들기
up → ps(상태) → logs(원인) → curl(실제 동작) → down(정리)
이 순서를 매번 반복
```

### 4) 환경 변수 활용

Dockerfile 또는 Compose에서 환경 변수를 주입해 서버 포트/모드를 바꿔본다.


### 5) GitHub SSH 키 설정 : 
위의 git 설정 참조

