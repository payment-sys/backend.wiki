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

<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/1c5689c2-05ff-456f-afde-4806b4a7fea8" />

# SSM Paramter Store나 env 서버를 통한 배포

1. Local에서 git push를 통해 GitHub에 코드를 올린다.  
2. GitHub에서 코드 형상 관리를 한다.  
3. GitHub Actions 트리거를 통해 워크플로우가 실행되면, Docker 이미지를 빌드하고 GHCR 같은 Container Registry에 저장한다.  
4. 애플리케이션 실행에 필요한 환경 변수는 GitHub Secrets가 아니라 AWS SSM Parameter Store에서 관리한다.  
5. GitHub Actions는 EC2에 접속해 배포 스크립트를 실행한다.  
6. EC2의 배포 스크립트는 IAM Role을 이용해 SSM Parameter Store에서 환경 변수 값을 조회한다.  
7. 조회한 값을 환경 변수로 주입한 뒤, GHCR에서 Docker 이미지를 pull하고 컨테이너를 실행한다.

<img width="1086" height="1448" alt="image" src="https://github.com/user-attachments/assets/9aa3a92d-1f5f-4c08-a76f-5e8b29cdd594" />
