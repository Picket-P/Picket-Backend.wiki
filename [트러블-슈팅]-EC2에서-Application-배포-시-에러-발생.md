# EC2에서 Application 배포 시 에러 발생

## ⚠️문제 상황

EC2에서 Application 실행 시 Redisson은 연결되지만, Lettuce를 연결할 시 에러가 발생하였음.

## 🤔문제 원인

EC2에서 Application 실행 시 Redisson은 연결되지만, Lettuce를 연결할 시 ElastiCache와 연결하지 않고 localhost:6379로 연결 시도하여 연결이 안되는 것이 오류 였음.

따라서 해당 코드를 찾아본 결과, RedisConfig에서 LettuceConnectionFactory를 Bean으로 등록하고 있었음.

```java
@Configuration
public class RedisConfig {

    @Bean
    LettuceConnectionFactory connectionFactory() {
        return new LettuceConnectionFactory();
    }

}
```

해당 LettuceConnectionFactory를 자세히 살펴본 결과 다음과 같은 코드가 존재함.

```java
public LettuceConnectionFactory() {
        this((LettuceClientConfiguration)(new MutableLettuceClientConfiguration()));
    }

    public LettuceConnectionFactory(String host, int port) {
        this((RedisStandaloneConfiguration)(new RedisStandaloneConfiguration(host, port)), new MutableLettuceClientConfiguration());
    }

    private LettuceConnectionFactory(LettuceClientConfiguration clientConfiguration) {
        this.phase = 0;
        this.autoStartup = true;
        this.earlyStartup = true;
        this.convertPipelineAndTxResults = true;
        this.eagerInitialization = false;
        this.shareNativeConnection = true;
        this.validateConnection = false;
        this.state = new AtomicReference(LettuceConnectionFactory.State.CREATED);
        this.log = LogFactory.getLog(this.getClass());
        this.lock = new ReentrantLock();
        this.pipeliningFlushPolicy = PipeliningFlushPolicy.flushEachCommand();
        this.standaloneConfig = new RedisStandaloneConfiguration("localhost", 6379);
        Assert.notNull(clientConfiguration, "LettuceClientConfiguration must not be null");
        this.clientConfiguration = clientConfiguration;
        this.configuration = this.standaloneConfig;
    }
```

코드와 같이 LettuceConnectionFactory()를 생성할경우, [[localhost:6739](http://localhost:6739/)](http://localhost:6739) 포트로 연결을 시도하는 것을 알 수 있었음.

## ❗해결 방법

Redis의 경우, Spring Boot에서 Redis 설정을 추가하면 LettuceConnectionFactory를 구성해주므로, 해당 RedisConfig 파일을 삭제하였음.

## ✅결과

삭제 이후 해당 Application을 EC2에 배포한 결과, 정상적으로 작동하는 것을 확인할 수 있었음.
![image (10)](https://github.com/user-attachments/assets/f0f4898f-4802-4751-964c-7f282527336b)
![image (11)](https://github.com/user-attachments/assets/15f0b5f7-c0b4-4ff6-a359-7ab93ea554d9)

