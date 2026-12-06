
# Docker-project

웹서비스설계 (2) 13주차 Docker 실습 과제

## 1. 프로젝트 소개

Docker 이미지와 컨테이너의 차이, 포트 연결,
파일 격리, 컨테이너의 재시작과 재생성,
v1에서 v2로의 변경 과정을 확인하기 위한 실습이다.

## 2. 실행 환경

- OS: Windows (x86-64)
- Docker Desktop: 4.101.0
- Docker Client: 29.10.1
- Docker Server: 29.10.1
- 컨테이너 환경: WSL 2 기반 Linux
- 기본 이미지: nginx:1.28-alpine

## 3. 파일 구성

- Dockerfile: Docker 이미지 빌드 설정
- .dockerignore: 이미지 빌드 시 제외할 파일 설정
- index.html: 웹페이지 파일
- README.md: 프로젝트 설명 및 실행 방법

## 4. 실행 방법

Docker Desktop을 실행한 후 프로젝트 폴더에서
다음 명령어를 순서대로 실행한다.

### 기본 이미지 다운로드

```powershell
docker pull nginx:1.28-alpine
```

### v2 이미지 빌드

```powershell
docker build -t wsd13ko:v2 .
```

### 컨테이너 실행

```powershell
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

### 브라우저 접속

http://127.0.0.1:18383

정상적으로 실행되면 Release v2 is online. 문구가 표시된다.

## 5. v1과 v2 변경 내용

| 구분 | v1 | v2 |
| --- | --- | --- |
| HTML 문구 | Release v1 is online. | Release v2 is online. |
| 이미지 태그 | wsd13ko:v1 | wsd13ko:v2 |
| 실습 당시 이미지 ID | fe2b7d323d1a | bffa7a38c5a6 |
| 호스트 포트 | 18381, 18382 | 18383 |
| 컨테이너 포트 | 80 | 80 |

index.html의 h1 문구를 v1에서 v2로 수정하였다.
수정된 HTML을 포함하는 새로운 이미지를 빌드하고
새로운 컨테이너를 실행하여 변경된 문구를 확인하였다.

기존 v1 컨테이너에는 변경 사항이 자동으로 반영되지 않았다.

현재 저장소의 index.html은 v2 상태이다.
v1을 재현하려면 h1 문구를 v1으로 변경하고
wsd13ko:v1 태그로 이미지를 빌드하면 된다.

이미지 ID는 실습 당시의 값이며,
다시 빌드할 경우 달라질 수 있다.

## 6. 실습 결과

- 이미지 빌드 및 컨테이너 실행 확인
- HTTP 요청 로그와 포트 연결 확인
- 컨테이너 중지 및 시작 확인
- 같은 이미지로 생성한 컨테이너의 파일 격리 확인
- 재시작과 삭제 후 재생성의 차이 확인
- v1에서 v2로 변경 후 웹페이지 비교
- 실습용 컨테이너 및 이미지 정리

## 7. 자원 정리

```powershell
docker stop wsd13ko-v2
docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

기본 Nginx 이미지와 로컬 프로젝트 파일은 유지한다.
