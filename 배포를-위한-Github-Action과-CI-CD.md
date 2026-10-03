# 배포 기본 틀

1. Local에서 코드 생성
2. 특정 서버에서 JAR나, docker 이미지 관리
3. env 저장소(서버 등)에서 env 생성
4. 만들어둔 배포 스크립트를 배포 대상 서버에서 실행

즉,
```
1. 코드 형상 관리 서버            == 깃허브
2. 배포 수행 서버                 == 깃허브 액션
3. 환경 변수 저장 서버            == 깃허브 시크릿 혹은 SSM Manager 혹은 센트럴 도그마
4. 실행 파일 저장 서버 (JAR = 실행 파일, docker 이미지 = 실행 패키지) == GHCR 혹은 MVN MANAGER
5. 프로세스 서버                  == EC2, 배포 스크립트 수
```
들이 필요한 것이다.

# github secret을 통한 배포

1. Local에서 git push를 통해 깃허브에 코드를 올린다.
2. GitHub에서 코드 형상관리를 한다.
3. GitHub Actions 트리거를 통해 깃허브 액션이 수행되면, 이미지를 특정 서버에 저장한다.
4. GitHub Actions에서 git secret의 환경 변수를 모아, `.env`를 생성한다.
4. GitHub Actions는 EC2에 접속하여 배포 스크립트를 수행한다.

<img width="1086" height="1348" alt="image" src="https://github.com/user-attachments/assets/1c5689c2-05ff-456f-afde-4806b4a7fea8" />

# SSM Paramter Store나 env 서버를 통한 배포

1. Local에서 git push를 통해 GitHub에 코드를 올린다.  
2. GitHub에서 코드 형상 관리를 한다.  
3. GitHub Actions 트리거를 통해 워크플로우가 실행되면, Docker 이미지를 빌드하고 GHCR 같은 Container Registry에 저장한다.  
4. 애플리케이션 실행에 필요한 환경 변수는 GitHub Secrets가 아니라 AWS SSM Parameter Store에서 관리한다.  
5. GitHub Actions는 EC2에 접속해 배포 스크립트를 실행한다.  
6. EC2의 배포 스크립트는 IAM Role을 이용해 SSM Parameter Store에서 환경 변수 값을 조회한다.  
7. 조회한 값을 환경 변수로 주입한 뒤, GHCR에서 Docker 이미지를 pull하고 컨테이너를 실행한다.

<img width="1086" height="1348" alt="image" src="https://github.com/user-attachments/assets/9aa3a92d-1f5f-4c08-a76f-5e8b29cdd594" />

# CICD 스크립트

### 1. CI: github action 트리거

```yml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch:  #수동 버튼 생성
```

github action 트리거를 설정한다.

1. main 브랜치에 push 되면 github action을 수행한다. 
2. main 브랜치에 PR이 생성/업데이트되면 실행한다.

### 2. permissions

```yml
permissions:
  contents: read
  packages: write
```

1. 레포지토리의 코드를 읽을 수 있음
2. Github Packges(GHCR 등)에 패키지나 Docker Image를 Push할 수 있음

### 3. jobs: build-and-push:

```yml
runs-on: ubuntu-latest
```

github action을 수행할 배포 수행 서버를 정함

```yml
name:  #job 이름
id:    #다른 step에서 참조할 식별자
uses:  #Github Actions의 라이브러리(?)
run:   #직접 shell 명령 실행
with:  #uses 에 넘기는 옵션
```

```yml
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      # 배포 가능한 코드인지 먼저 테스트와 커버리지 기준으로 검증한다.
      - name: Run tests
        run: ./gradlew --no-daemon test jacocoTestCoverageVerification

      # 테스트를 통과한 애플리케이션 JAR를 생성한다.
      - name: Build bootJar
        run: ./gradlew --no-daemon bootJar

      # GHCR 로그인, Main Push 일 때만 CD가 진행되기 때문에 그때만 진행
      - name: Log in to GHCR
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # metadata 생성
      - name: Extract image metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository_owner }}/payment-backend
          tags: |
            type=raw,value=sha-${{ github.sha }}
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}

      # 이미지 빌드. main push 일 때만 ghcr push 진행
      - name: Build Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```