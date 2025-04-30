# SpringBootTest 적용시 Github Actions Workflow에서 테스트가 실패하는 경우

## ⚠️문제 상황

팀원이 기능 구현 및 테스트 코드 작성을 완료한 후, Pull Request를 생성하였음.

Pull Request 생성 시, GitHub Actions를 통하여 해당 Application이 빌드가 잘 되는지 테스트 해보는 Workflow를 거침.

하지만 해당 Pull Request에서는 테스트 부분에서 계속되는 오류가 발생하였음.

![image (12)](https://github.com/user-attachments/assets/98003f39-afff-436d-a5e4-4d0547e9279b)

```bash
Run ./gradlew clean build --no-daemon
Downloading https://services.gradle.org/distributions/gradle-8.13-bin.zip
.............10%.............20%.............30%.............40%.............50%.............60%.............70%.............80%.............90%.............100%

Welcome to Gradle 8.13!

Here are the highlights of this release:
 - Daemon JVM auto-provisioning
 - Enhancements for Scala plugin and JUnit testing
 - Improvements for build authors and plugin developers

For more details see https://docs.gradle.org/8.13/release-notes.html

To honour the JVM settings for this build a single-use Daemon process will be forked. For more on this, please refer to https://docs.gradle.org/8.13/userguide/gradle_daemon.html#sec:disabling_the_daemon in the Gradle documentation.
Daemon will be stopped at the end of the build 
> Task :clean UP-TO-DATE
> Task :compileJava
> Task :processResources
> Task :classes
> Task :resolveMainClassName
> Task :bootJar
> Task :jar
> Task :assemble
Note: /home/runner/work/Picket-Backend/Picket-Backend/src/test/java/com/example/picket/integration/session/RedisSessionTest.java uses or overrides a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

> Task :compileTestJava

> Task :processTestResources NO-SOURCE
> Task :testClasses
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

156 tests completed, 1 failed
> Task :test

RedisSessionTest > initializationError FAILED
    java.lang.IllegalStateException at DefaultCacheAwareContextLoaderDelegate.java:180
        Caused by: org.springframework.beans.factory.BeanCreationException at AbstractAutowireCapableBeanFactory.java:1812
            Caused by: jakarta.persistence.PersistenceException at AbstractEntityManagerFactoryBean.java:431
                Caused by: org.hibernate.exception.JDBCConnectionException at SQLStateConversionDelegate.java:100
                    Caused by: com.mysql.cj.jdbc.exceptions.CommunicationsException at SQLError.java:165
                        Caused by: com.mysql.cj.exceptions.CJCommunicationsException at Constructor.java:500
                            Caused by: java.net.ConnectException at Net.java:-2

> Task :test FAILED

[Incubating] Problems report is available at: file:///home/runner/work/Picket-Backend/Picket-Backend/build/reports/problems/problems-report.html
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':test'.
> There were failing tests. See the report at: file:///home/runner/work/Picket-Backend/Picket-Backend/build/reports/tests/test/index.html

* Try:
> Run with --scan to get full insights.

BUILD FAILED in 59s
8 actionable tasks: 7 executed, 1 up-to-date
Error: Process completed with exit code 1.
```

## 🤔문제 원인

기존 테스트 코드는 `@SpringBootTest`를 사용하지 않고, `@ExtendWith(MockitoExtension.class)` 를 사용하였음.

이후 `@SpringBootTest`를 사용한 테스트 코드가 작성 되었고, 해당 테스트를 돌리기 위해선 DB, Redis 등 연결이 필요하였음.

해당 연결을 해주지 않았기 때문에, 위 코드와 같이 `initializationError FAILED` 에러가 발생하였음.

## ❗해결 방법

따라서 DB와 Redis 연결을 GitHub Actions Workflow 내에서 해준다면 해결이 될것이라 생각하였음.

기존 docker-compose.yml 파일을 재사용하여 pullrequest.yml 파일을 다음과 같이 수정하였음.

```java
name: 🛠️ Build & Test PR

on:
  pull_request:
    types:
      - opened
      - synchronize

jobs:
  test:
    runs-on: ubuntu-latest
    name: 🧪 Run Gradle Build & Tests

    steps:
      # 1. 최신 코드 체크아웃
      - name: 📦 Checkout Repository
        uses: actions/checkout@v4

      # 2. Docker Compose 설치
      - name: 🐳 Install Docker Compose
        run: |
          sudo curl -L "https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
          sudo chmod +x /usr/local/bin/docker-compose
          docker-compose --version

      # 3. Docker Compose로 서비스 실행
      - name: 🚀 Start Services with Docker Compose
        run: |
          docker-compose up -d
          # 컨테이너가 완전히 준비될 때까지 대기
          until docker-compose ps | grep -q "healthy"; do
            echo "Waiting for services to be healthy..."
            sleep 5
          done

      # 4. gradlew 실행 권한 부여
      - name: 🔐 Grant Execute Permission for gradlew
        run: chmod +x ./gradlew

      # 5. Java/Gradle 환경 설정
      - name: ☕ Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      # 6. Gradle 캐시 설정
      - name: ⚡ Cache Gradle Dependencies
        uses: actions/cache@v4
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      # 7. Gradle 빌드 실행
      - name: 🏗️ Build with Gradle
        run: ./gradlew clean build --no-daemon
```

코드와 같이, Docker Compose를 설치하고 프로젝트 내에 존재하는 docker-compose.yml 파일을 빌드하여 컨테이너에서 MySQL과 Redis가 실행 되도록 설정하였음.

## ✅결과

![image (13)](https://github.com/user-attachments/assets/3dae8f18-4f8e-4d29-a597-fa7cc0018199)

코드 수정 이후, 해당 테스트가 GitHub Actions Workflow 내에서 정상적으로 동작되어 테스트가 성공적으로 이루어졌음.