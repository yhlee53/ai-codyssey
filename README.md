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
docker exec -it vol-test2 bash -lc "cat /data/hello.txt"   # 컨테이너 삭제해도 데이터 유지됨을 증명
```

## 12) Git 설정 및 GitHub/VSCode 연동
```bash
yhlee537124@c4r7s8 web % git init
/Users/yhlee537124/codyssey/practice/web/.git/ 안의 기존 깃 저장소를 다시 초기화했습니다
yhlee537124@c4r7s8 web % ls
Dockerfile	site
yhlee537124@c4r7s8 web % ls -a
.		..		.git		Dockerfile	site
yhlee537124@c4r7s8 web % git add .
yhlee537124@c4r7s8 web % git status
현재 브랜치 main

아직 커밋이 없습니다

커밋할 변경 사항:
  (스테이지 해제하려면 "git rm --cached <파일>..."을 사용하십시오)
	새 파일:       Dockerfile
	새 파일:       site/index.html

yhlee537124@c4r7s8 web % git commit -m "1st commit"
[main (최상위-커밋) 144bf80] 1st commit
 Committer: yhlee53 <yhlee537124@c4r7s8.codyssey.kr>
이름과 전자메일 주소를 사용자 이름과 호스트 이름을 이용해서
자동으로 설정했습니다. 이 정보가 맞는지 확인하십시오. 이 메시지를
보지 않으려면 정보를 명시적으로 설정하십시오:

    git config --global user.name "내 이름"
    git config --global user.email you@example.com

이렇게 한 다음, 이 커밋에 사용한 신원 정보를 다음과 같이 해서 바꿀 수 있습니다:

    git commit --amend --reset-author

 2 files changed, 15 insertions(+)
 create mode 100644 Dockerfile
 create mode 100644 site/index.html
yhlee537124@c4r7s8 web % git config --global user.name "yhlee53"
yhlee537124@c4r7s8 web % git config --global user.email "yhlee53@daum.net"
yhlee537124@c4r7s8 web % git status                                       
현재 브랜치 main
커밋할 사항 없음, 작업 폴더 깨끗함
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
yhlee537124@c4r7s8 web % cat ~/.ssh/id_ed25519.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIF80ZEZax8k0sU2EFM9Lgny52IAvsNSr46Vc8FAEpHnD yhlee53@daum.net
yhlee537124@c4r7s8 web % git remote -v
yhlee537124@c4r7s8 web % git remote add origin git@github.com:yhlee53/ai-codyssey.git
yhlee537124@c4r7s8 web % git remote -v                                               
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

```
(GitHub 로그인/연동 스크린샷 링크 — 토큰/비밀번호 미노출)
![포스크린샷1](./docs/images/shot1.png)


## 13) 트러블슈팅 (2건 이상)
### 문제 1
- 문제:
- 원인 가설:
- 확인:
- 해결/대안:

### 문제 2
- 문제:
- 원인 가설:
- 확인:
- 해결/대안:
