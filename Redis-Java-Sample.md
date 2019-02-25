> [full code github](https://github.com/kimscott/msa-sample-redis)

### springboot 2 기준 / spring-redis
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
<dependency>
	<groupId>redis.clients</groupId>
	<artifactId>jedis</artifactId>
</dependency>
```

## 1. 캐쉬로 Redis 사용
#### 첫번째로 spring 설정 yaml 파일 이다.  
#### application.yaml
```yaml
spring:
  redis:
    host: my-redis-master
    port: 6379
    password: secretpassword
  cache:
    redis:
      cache-null-values: false
      use-key-prefix: true
    type: redis        # spring.cache 를 redis 로 사용하도록 선언
```
#### bean 을 등록하는 파일은 아래처럼 따로 Config 파일을 생성하여 만드는게 좋다.  
#### RedisConfig.java
``` java
@Configuration
@EnableCaching
public class RedisConfig {

    @Autowired
    private Environment environment;
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        RedisStandaloneConfiguration redisConf = new RedisStandaloneConfiguration();
        redisConf.setHostName(environment.getProperty("spring.redis.host"));
        redisConf.setPort(Integer.parseInt(environment.getProperty("spring.redis.port")));
        redisConf.setPassword(RedisPassword.of(environment.getProperty("spring.redis.password")));

        JedisConnectionFactory connectionFactory = new JedisConnectionFactory(redisConf);
        return connectionFactory;
    }

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        RedisCacheConfiguration cacheConfig = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofSeconds(600))  // 케쉬데이터 저장 시간
                .disableCachingNullValues();        // 케쉬는 null 을 허용 안함
        return cacheConfig;
    }
    @Bean
    public RedisCacheManager cacheManager() {
        RedisCacheManager rcm = RedisCacheManager.builder(redisConnectionFactory())
                .cacheDefaults(cacheConfiguration())
                .transactionAware()
                .build();
        return rcm;
    }
}
```
설명  
@EnableCaching 를 선언하여 Spring Data cache 를 사용하도록 선언한다.  

#### 실제 사용법
Spring 의 cache 관련 Annotation을 사용하여 쉽게 구현이 가능하다.  

#### Service.java
```java
    /**
     * @Cacheable 은 key 에 해당하는 cache 값이 있으면 cache 를 조회하고,
     * key 에 해당하는 cache 값이 없으면 메서드 안쪽의 내용을 실행하여 결과값을 key 에 저장하는 역할을 한다.
     */
    @Cacheable(value = "app", key = "#userName")
    public Customer getName(String userName){
        LOGGER.info("find name from jdbc {}", userName);
        return customerRepository.findByUserName(userName);
    }

    /**
     * @CachePut cache 에 저장을 한다.
     */
    @CachePut(value = "app", key = "#customer.userName")
    @Transactional
    public Customer saveCache(Customer customer) {
        return customerRepository.save(customer);
    }

    /**
     * @CacheEvict 캐쉬를 지운다,
     */
    @Caching(evict = {
            @CacheEvict(value = "app"),
            @CacheEvict(value = "app", key="#customer.userName")
    })
    public String deleteCacheList(Customer customer) {
        return "";
    }
```

## 2. 데이터 저장소로 Redis 사용

## 3. PUB/SUB 으로 Redis 사용