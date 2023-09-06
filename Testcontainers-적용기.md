## 개요
우리 프로젝트에서 github actions를 통한 CI/CD 환경이 구축되어 있습니다. 그런데 비용적인 문제로 테스트를 따로 돌릴 추가 EC2 환경이 구축되어 있지 않아 로컬에서만 테스트를 수행하고 있었습니다. <br>
물론 h2 인메모리 데이터베이스를 이용하는 방법도 있었지만 운영환경과 동일한 환경에서 테스트를 돌리는 것이 의미가 있다고 생각했습니다. 예를 들어 Spring Framework의 `@Transacational` 애노테이션 같은 경우 isolation, propagation의 속성을 DB에서 제공해주는 기본 전략을 그대로 이용합니다. 이렇게 운영환경과 로컬환경이 다를 때 발생할 수 있는 문제를 잡지 못하고 운영환경에서 에러를 경험할 수 있기 때문에 운영환경과 동일하게 테스트환경을 구축하려 합니다. 이를 위해 docker를 사용한 테스트를 수행하고 있는데 이와 함께 Testcontainers를 적용해보려 합니다.

## Testcontainers
어떻게 적용했는지에 들어가기에 앞서, [Testcontainers](https://testcontainers.com/)가 무엇인지에 대해 간단하게 소개하겠습니다.<br>
테스트 컨테이너는 테스트에서 `도커 컨테이너를 실행할 수 있는 라이브러리`입니다. 
테스트 컨테이너를 이용하게 되면 테스트 실행시 DB를 설정하거나 별도의 프로그램 또는 스크립트를 실행할 필요 없어지고 보다 Production에 가까운 테스트를 만들 수 있게 됩니다.

즉 아래와 같은 장점이 있습니다.

- 환경 독립성
  - Testcontainers는 도커를 사용하기 때문에 로컬 환경, CI/CD 파이프라인, 프로덕션 환경 등에서 동일한 테스트 환경을 구축할 수 있습니다.
- 높은 확장성
  - 다양한 서비스와 모듈을 지원하므로, 필요한 경우 새로운 서비스를 추가와 기존 서비스를 업데이트가 쉽습니다.

특히 `멱등성`을 보장함으로써 테스트의 신뢰성을 높일 수 있습니다.

단점으로는 테스트가 느려진다는 단점이 있습니다.

## Testcontainers 설치
현재 테스트에서는 JUnit 5를 사용하고 있기 떄문에 build.gradle에 아래와 같은 dependency를 추가합니다. 
https://java.testcontainers.org/test_framework_integration/junit_5/

```gradle
testImplementation "org.testcontainers:junit-jupiter:1.18.3"
```

나머지를 설명하기에 앞서 위 dependency를 추가했다면 아래 두 가지 애노테이션을 사용할 수 있게 됩니다.
- `@Testcontainers`
  - JUnit 5 확장팩으로 테스트 클래스에 `@Container`를 사용한 필드를 찾아 컨테이너 라이프 사이클 관련 메서드를 실행시켜줍니다.
- `@Container`
  - 인스턴스 필드에 사용하면 모든 테스트마다 컨테이너를 재시작합니다.
  - static 필드에 사용하면 클래스 내부 모든 테스트에서 동일한 컨테이너를 재사용합니다.

Testcontainers는 여러 모듈들을 제공해주는데, 각 모듈들은 별도로 설치해야됩니다.

우리 프로젝트에서는 MySQL, redis를 사용하고 있기 때문에 아래 dependency들을 추가합니다.
```gradle
testImplementation 'org.testcontainers:mysql:1.18.3'
testImplementation 'com.redis.testcontainers:testcontainers-redis-junit:1.6.4'
```

### MySQL 모듈
MySQL 모듈을 사용하게 되면 추가적인 설정이 필요합니다.
Testcontainers가 띄운 docker container에 접속하기 위한 정보인데요, 아래와 같이 application-test.yml 파일에 DB 접속정보를 기입합니다.
```yaml
spring:
  datasource:
    url: jdbc:tc:mysql:8.0.34:///{데이터베이스이름}
    username: root
    password: root
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
```
특이한 점은 호스트 정보를 기입하지 않는다는 점이고 jdbc:tc:mysql과 같이 `tc`가 붙는다는 점 같습니다.
또한 driver-class가 다르기 때문에 반드시 명시해주어야 합니다.

## 테스트 컨테이너 클래스 작성
현재 redis, mysql 컨테이너를 띄워야 하는 상황이기 때문에 먼저 컨테이너를 만드는 클래스를 작성합니다.
```java
public abstract class TestContainer {

    static final GenericContainer redis = new GenericContainer(DockerImageName.parse("redis"))
            .withExposedPorts(6379);

    static final MySQLContainer mySQLContainer = new MySQLContainer(DockerImageName.parse("mysql:8.0.34"))
            .withDatabaseName("second_hand")
            .withUsername("root")
            .withPassword("root");

    static {
        redis.start();
        mySQLContainer.start();
    }

    @DynamicPropertySource
    public static void overrideProps(DynamicPropertyRegistry registry) {
        registry.add("redis.host", redis::getHost);
        registry.add("redis.port", () -> redis.getMappedPort(6379));
    }
}
```

```java
   static final GenericContainer redis = new GenericContainer(DockerImageName.parse("redis"))
            .withExposedPorts(6379);
```
Docker 에서 `redis` 이미지를 pull 받아 docker container 포트를 6379포트로 노출시킵니다.

```java
   static final MySQLContainer mySQLContainer = new MySQLContainer(DockerImageName.parse("mysql:8.0.34"))
            .withDatabaseName("second_hand")
            .withUsername("root")
            .withPassword("root");
```
Docker에서 `msyql:8.0.34` 이미지를 pull 받아 MySQL 컨테이를 띄웁니다. 초기 DB이름, username, password를 설정합니다.

```java
    static {
        redis.start();
        mySQLContainer.start();
    }
```
static 필드로 각 컨테이너를 시작합니다.

```java
    @DynamicPropertySource
    public static void overrideProps(DynamicPropertyRegistry registry) {
        registry.add("redis.host", redis::getHost);
        registry.add("redis.port", () -> redis.getMappedPort(6379));
    }
```
`@DynamicPropertySource` 애노테이션을 이용해 redis 설정정보를 기입합니다.
이렇게 하면 application.yml 파일에 아래와 같은 정보를 추가하는 것과 같습니다.
```yaml
redis:
  host: ~
  port: 6379
```
redis container가 호스트의 어떤 포트와 연결될지 모르기 때문에 위와 같이 작성했습니다.

## 결론
Testcontainers 및 도커를 이용하여 테스트 환경을 구축해보았습니다.
Testcontainers는 많은 장점이 있지만 몇 가지 단점이 존재하는 것 같습니다.

도커 컨테이너를 사용해 테스트 환경을 구성하기 때문에 로컬 환경의 리소스 고려가 필요합니다. 여러 컨테이너를 사용해 테스트를 수행할 경우 시스템 리소스(메모리, CPU, 디스크 공간)이 필요할 것 같습니다. 또한 테스트 환경을 구성하기 위해 필요한 도커 이미지를 다운받는데 이미지의 크기가 커질 수록 다운로드 시간이 길어져 테스트 수행시간이 길어질 수 있습니다.
 증가할 수 있습니다.

하지만 운영 환경과 가장 비슷한 테스트 환경을 구축하고 멱등성을 보장하기 때문에 단점이 있음에도 불구하고 사용하기에는 좋은 것 같습니다.
