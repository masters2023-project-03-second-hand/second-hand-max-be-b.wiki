## 개요
이전 우리팀의 인프라 구조는 아래와 같았습니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/947b7666-6aec-4fd2-be3b-3a3d06e64d90)

하지만 위와 같은 구조를 가졌을 때 docker hub에 public하게 프로젝트의 파일이 올라가게 되는 문제가 있었습니다.
물론 해당 image를 private으로 바꿀 수 있지만 무료로는 계정당 하나의 private image만 올릴 수 있었고 나머지는 public하게 올릴 수 밖에 없는 문제가 있었습니다.

그래서 Github packages 의 [Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)(GHCR)를 사용하게 되었습니다.

## 사용법
Ghcr을 사용하는 법은 간단합니다. github packages에 접근할 수 있는 access token을 발급받은 후 ghcr에 로그인해 빌드한 프로젝트를 push 하면 됩니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/b26ab191-f7ca-4c0d-a26b-627348b4c225)

### ghcr 로그인
먼저 ghcr에 로그인한 후 빌드한 이미지를 배포하면 되는데요, 아래 명령어를 통해 로그인할 수 있습니다.
```bash
cat 토큰파일 | docker login ghcr.io -u {github Id 입력} --password-stdin

ex.) cat TOKEN.txt | docker login ghcr.io -u 23yong --password-stdin
```

### build & push
그리고 빌드한 프로젝트를 이미지로 만들어 빌드하고 ghcr에 푸시하면 됩니다.
이때 특이한 점은 `docker tag {이미지 이름:tag} ghcr.io/{github Id}/{이미지 이름:tag}`를 통해서 이미지를 태깅한다는 점입니다. <br>
이후 태깅한 이미지를 푸시하면됩니다.

```bash
docker tag second-hand:0.0 ghcr.io/23yong/second-hand:0.0

docker push ghcr.io/23yong/second-hand:0.0
```

### 푸시된 이미지 확인
위 작업이 완료되면 아래와 같이 이미지가 푸시된 것을 확인할 수 있습니다.

![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/c098ea33-4962-406b-8b5e-6244c1fb3263)

### github actions에서 적용
이제 위 작업을 github actions에서 자동화 해보겠습니다.

먼저 전체 github actions 파일을 보여드리겠습니다.
```yaml
name: CI/CD

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - develop
      - main

jobs:
  backend-deploy:
    runs-on: ubuntu-latest
    steps:
      # SOURCE 단계 - 저장소 Checkout
      - name: Checkout-source code
        uses: actions/checkout@v3
        with:
          token: ${{ secrets.PRIVATE_REPO_ACCESS_TOKEN }}
          submodules: true

      # JDK 설치
      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      # Gradle 실행권한 부여
      - name: Grant execute permission to gradlew
        run: chmod +x ./gradlew

      # Spring boot application 빌드
      - name: Build with gradle
        run: ./gradlew clean build

      # docker image 빌드
      - name: Build docker image
        run: docker build -t 23yong/second-hand .

      # GHCR(github container registry) 로그인
      - name: Login to GHCR
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{secrets.GH_USER}}
          password: ${{secrets.PRIVATE_REPO_ACCESS_TOKEN}}

      # Build & Push to GHCR
      - name: Build and push
        uses: docker/build-push-action@v2
        id: docker_build
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/${{secrets.GH_USER}}/secondhand:0.0

      # Copy docker-compose-deploy.yml
      - name: Deliver docker-compose-deploy.yml file
        uses: appleboy/scp-action@master
        with:
          host: ${{ secrets.WAS_HOST }}
          username: ${{ secrets.WAS_USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.WAS_SSH_PORT }}
          source: "docker-compose-deploy.yml"
          target: "/home/ubuntu"

      # WAS 인스턴스 접속 & 애플리케이션 실행
      - name: Connect to WAS & Execute Application
        uses: appleboy/ssh-action@v0.1.6
        with:
          host: ${{ secrets.WAS_HOST }}
          username: ${{ secrets.WAS_USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          port: ${{ secrets.WAS_SSH_PORT }}
          script: |
            echo ${{secrets.PRIVATE_REPO_ACCESS_TOKEN}} >> TOKEN.txt
            cat TOKEN.txt | docker login https://ghcr.io -u ${{secrets.GH_USER}} --password-stdin
            
            docker-compose -f docker-compose-deploy.yml down -v
            docker-compose -f docker-compose-deploy.yml pull
            docker-compose -f docker-compose-deploy.yml up -d
            docker image prune -f
```

먼저 프로젝트 jar 파일을 도커 이미지로 빌드합니다.
```yaml
      # docker image 빌드
      - name: Build docker image
        run: docker build -t 23yong/second-hand .
```

이를 ghcr에 올려야 하기 때문에 ghcr에 로그인합니다.
```yaml
      # GHCR(github container registry) 로그인
      - name: Login to GHCR
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{secrets.GH_USER}}
          password: ${{secrets.PRIVATE_REPO_ACCESS_TOKEN}}
```

그리고 빌드 & 푸시!
```yaml
      # Build & Push to GHCR
      - name: Build and push
        uses: docker/build-push-action@v2
        id: docker_build
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: |
            ghcr.io/${{secrets.GH_USER}}/secondhand:0.0
```

이제 해당 이미지를 EC2 환경에서 pull 받아야 합니다.
```yaml
          script: |
            echo ${{secrets.PRIVATE_REPO_ACCESS_TOKEN}} >> TOKEN.txt
            cat TOKEN.txt | docker login https://ghcr.io -u ${{secrets.GH_USER}} --password-stdin
            
            docker-compose -f docker-compose-deploy.yml down -v
            docker-compose -f docker-compose-deploy.yml pull
            docker-compose -f docker-compose-deploy.yml up -d
            docker image prune -f
```

이때 ghcr에 접근할 수 있어야 하기 때문에 맨 처음 단계에서 발급받았던 access token을 이용해 로그인합니다.
이후 이미지를 pull받아 컨테이너를 실행시켜주면 성공하게 됩니다.

## 결론
docker hub는 private을 하나 밖에 못만들지만 github container registry를 사용해 여러 개의 private 이미지도 관리할 수 있어 개인이 사용하기에 좋다고 생각합니다.