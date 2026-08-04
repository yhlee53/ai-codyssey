# 개발 워크스테이션 구축

## 1) 프로젝트 개요
로컬 개발 환경(터미널/권한, Docker, Git/GitHub)을 직접 세팅하고, 재현 가능한 웹 서버 컨테이너를 구성한 결과를 기록한다.

## 2) 실행 환경
- OS: macOS (버전: `sw_vers -productVersion` 결과 붙여넣기)
- Shell: (`echo $SHELL` 결과)
- Docker 엔진: OrbStack
- Docker: (`docker --version` 결과)
- Git: (`git --version` 결과)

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
# 변경 전

# 변경 후

```
- r/w/x, 755, 644 설명: (본인 말로 정리)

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
$ docker run hello-world

$ docker run -it ubuntu bash
# ls, echo 결과

```
- attach / exec 차이 관찰 정리: (본인 정리)

## 9) 커스텀 이미지 (Dockerfile)
- 선택한 베이스: (예: nginx:alpine)
- 커스텀 포인트: (각 항목 목적 요약)

```bash
$ docker build -t my-web:1.0 .
$ docker run -d -p 8080:80 --name my-web-8080 my-web:1.0
$ curl http://localhost:8080

```

## 10) 포트 매핑 접속 증거
(브라우저 주소창 + 화면 스크린샷 링크)

## 11) 바인드 마운트 & 볼륨 영속성
```bash
# 바인드 마운트 - 변경 전/후

# 볼륨 생성/연결/검증

```

## 12) Git 설정 및 GitHub/VSCode 연동
```bash
$ git config --list

```
(GitHub 로그인/연동 스크린샷 링크 — 토큰/비밀번호 미노출)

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
