---
학습일: 2026-12-14
출처: 인터넷 강의
학습구간: Cache Aside 전략
검토상태: 초안
---

# Cache-Aside 전략

쇼핑몰에서 두 사람이 같은 상품을 차례로 열었다. 첫 번째 사람에게 보여 준 가격을 잠시 보관해 두면, 두 번째 사람에게도 같은 가격을 보여 주기 위해 데이터베이스(DB)를 다시 조회할 필요가 없다. 이렇게 자주 쓰는 데이터의 사본을 빠르게 꺼내 쓸 수 있도록 보관하는 곳이 **캐시**다.

**Cache-Aside는 애플리케이션이 캐시를 먼저 확인하고, 원하는 값이 없으면 원본 저장소에서 직접 읽어 캐시를 채우는 방식이다.** 여기서는 가격의 원본을 DB에 두고 Redis를 캐시로 사용한다.

## 같은 상품을 두 번 열면 DB는 몇 번 조회할까?

상품 42의 가격은 10,000원이고, 처음에는 Redis에 가격이 없다. 두 번째 요청은 첫 번째 요청이 끝난 뒤에 들어온다고 가정하자.

| 순서 | 첫 번째 조회 | 두 번째 조회 |
| --- | --- | --- |
| 1. Redis에서 가격 확인 | 값이 없음 · 캐시 미스(Miss) | 10,000원이 있음 · 캐시 히트(Hit) |
| 2. DB에서 가격 조회 | 10,000원을 읽음 | 생략 |
| 3. Redis에 가격 저장 | 10,000원을 저장 | 생략 |
| 4. 사용자에게 응답 | 10,000원 | 10,000원 |

두 사람에게 같은 가격을 보여 주는 동안 **DB 조회는 한 번** 발생했다. 두 번째 요청은 Redis에서 값을 읽는 시간이 DB 조회 시간보다 짧은 만큼 이득을 본다.

실제 요청이 들어올 때까지 데이터 적재를 미루는 방식을 **지연 적재(Lazy Loading)**라고 한다. 조회하지 않는 상품까지 미리 저장할 필요가 없어 메모리를 아낄 수 있다. 반면 첫 요청에는 DB 조회에 캐시 확인과 저장 비용까지 더해진다. 매번 다른 상품을 한 번씩만 조회한다면 오히려 느려질 수 있다.

> [!info] 캐시 미스가 발생하면 누가 DB를 조회할까?
> Cache-Aside에서는 애플리케이션이 DB를 조회하고 결과를 캐시에 저장한다. Read-Through에서는 캐시 계층에 설정된 로더가 이 작업을 맡는다.

## 가격을 9,000원으로 내렸는데 왜 10,000원이 보일까?

판매자가 DB의 가격을 9,000원으로 바꿔도 Redis에 남은 사본은 자동으로 바뀌지 않는다. 세 번째 사람의 요청이 캐시에 적중하면 애플리케이션은 DB를 확인하지 않고 10,000원을 반환한다. **캐시 히트가 최신 값을 보장하지는 않는다.**

### 가격을 바꾼 뒤 이전 사본을 삭제한다

이전 사본을 더 이상 사용하지 못하게 하는 일을 **캐시 무효화(Cache Invalidation)**라고 한다. 일반적인 처리 순서는 다음과 같다.

1. DB에서 가격을 9,000원으로 변경하고 트랜잭션을 커밋한다. 이 시점에 변경이 확정된다.
2. Redis에서 상품 42의 가격 키를 삭제한다.
3. 다음 조회에서 캐시 미스가 발생하면 DB에서 9,000원을 읽어 Redis를 다시 채운다.

캐시부터 삭제하면 DB 변경이 확정되기 전에 다른 요청이 이전 가격을 읽어 캐시에 다시 넣을 수 있다. DB를 먼저 변경하면 이 위험을 줄일 수 있지만, 다음 두 경우는 여전히 남는다.

| 상황 | 결과와 대응 |
| --- | --- |
| DB 변경 후 Redis 삭제 실패 | 이전 가격이 남는다. 실패를 기록하고 삭제를 재시도한다. |
| 변경 전에 10,000원을 읽은 요청이 무효화 이후에 저장을 완료 | 이미 삭제한 이전 가격이 되살아난다. 최신성이 중요하면 저장 시 데이터 버전을 비교하거나 원본을 다시 확인한다. |

캐시를 저장할 때 **TTL(Time To Live)**을 지정하면 일정 시간이 지난 뒤 해당 사본이 만료된다. 예를 들어 TTL이 5분이면 저장한 시점부터 5분 동안만 그 사본을 사용할 수 있다. 이전 값이 다시 저장되면 만료 시간도 새로 시작할 수 있으므로, 결제처럼 정확한 금액이 필요한 시점에는 기준이 되는 가격을 별도로 검증해야 한다.

## 인기 상품의 캐시가 만료되면 어떻게 될까?

앞에서는 두 사람이 차례로 상품을 열었다. 이번에는 할인 행사 직후 100명이 동시에 상품 42를 연다고 가정하자. 첫 요청이 캐시를 채우기 전에 100개 요청이 모두 캐시 미스를 확인하면, 같은 가격을 읽는 DB 조회가 최대 100번 발생할 수 있다. 이처럼 캐시를 다시 채우려는 요청이 한꺼번에 원본 저장소로 몰리는 현상을 **캐시 스탬피드(Cache Stampede)**라고 한다.

### 같은 상품을 찾는 요청끼리 결과를 공유한다

**요청 결합(Request Coalescing)**은 같은 키에 대해 이미 진행 중인 조회가 있으면 뒤따르는 요청이 그 결과를 기다려 함께 쓰는 방식이다. 상품 42의 가격을 기다리는 동안에도 상품 43의 가격은 독립적으로 조회할 수 있다.

- **한 프로세스 안에서** Go의 [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)는 같은 Group과 키를 사용하는 동시 호출에 실행 결과를 공유한다.
- **여러 서버 사이에서** [Redisson 분산 락](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/)으로 특정 키를 다시 채울 서버를 조율할 수 있다. 락 자체는 결과를 전달하지 않으므로 각 서버가 Redis를 다시 확인해야 한다.

예를 들어 서버 A가 가격을 채우는 동안 서버 B는 락을 기다린다. B가 락을 얻은 뒤 **캐시를 다시 확인**하면 A가 저장한 가격을 사용할 수 있다. 이 단계를 생략하면 두 서버가 순서대로 같은 DB 조회를 반복한다. 실제 구현에서는 대기 시간을 제한하고 예외가 발생해도 확보한 락을 해제해야 한다.

### 캐시 전체가 비어 있다면?

새 Redis 클러스터로 전환한 직후에는 여러 상품의 첫 조회가 모두 DB로 향할 수 있다. 이렇게 캐시에 데이터가 충분히 쌓이지 않은 초기 상태를 **콜드 스타트(Cold Start)**라고 한다.

서로 다른 상품에 대한 요청은 하나로 합칠 수 없다. 이때는 인기 상품부터 미리 적재하는 **사전 적재(Pre-warming)**가 유용하다. 사전 적재 자체가 DB에 부담을 주지 않도록 한 번에 읽는 양과 속도를 제한한다.

## Redis나 DB에 장애가 발생하면 어떻게 대응할까?

캐시 미스는 Redis가 정상적으로 응답했지만 값이 없는 경우다. Redis 연결이 끊어지면 값이 있는지조차 알 수 없다. 두 상황을 구분해야 장애가 발생했을 때 DB로 넘길 요청량을 제어할 수 있다.

| 장애 상황 | 가격 조회 처리 |
| --- | --- |
| Redis만 장애 | 짧은 시간 안에 캐시 조회를 중단하고 DB가 감당할 수 있는 범위에서 직접 조회한다. |
| DB만 장애 | 이전 가격 표시가 허용되는 화면에서는 캐시 값을 사용한다. 캐시에도 값이 없으면 가격 조회가 불가능함을 알린다. |
| 둘 다 장애 | 가격 확인과 결제를 일시 제한하고, 제공할 수 있는 다른 기능을 유지한다. |

초당 10,000건의 요청 중 99%가 캐시에 적중하면 평소 DB 조회는 초당 100건이다. 요청당 DB 조회가 한 번이라면 Redis 장애 시 모든 요청을 DB로 넘기는 순간 초당 10,000건, **평소의 100배**까지 늘어날 수 있다.

이때 상품 설명은 계속 보여 주되 검증할 수 없는 가격은 숨기고 결제를 잠시 제한할 수 있다. 이처럼 장애가 발생해도 가능한 기능을 유지하도록 서비스 범위를 줄이는 방식을 **Graceful Degradation**이라고 한다.

## Spring에서 직접 구현해 보기

### 캐시 키로 무엇을 구분할까?

상품 42의 가격은 `product:price:42:v1`이라는 키로 저장한다. 상품 설명과 가격을 구분하고, 가격만 바뀌었을 때 해당 키만 삭제할 수 있다. 사용자 프로필에도 같은 원칙을 적용하면 `profile:502:v1`처럼 표현할 수 있다.

여기서 `v1`은 저장 형식의 버전이다. 가격을 숫자에서 통화 단위가 포함된 객체로 바꿀 때 `v2`를 사용하면 기존 값을 새 형식으로 잘못 읽는 일을 피할 수 있다. 가격 자체가 바뀌면 앞에서 설명한 무효화가 여전히 필요하다.

### 조회와 적재를 한곳에 모으기

아래 예제는 Spring Data Redis의 `StringRedisTemplate`을 사용한다. 호출하는 쪽은 키, TTL, 캐시 미스일 때 실행할 조회 함수를 전달한다. 조회 함수는 문자열을 반환하며, 결과가 없으면 `null`을 반환한다고 가정한다.

```java
import java.time.Duration;
import java.util.function.Supplier;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

@Component
public class CacheAside {
    private final StringRedisTemplate redis;

    public CacheAside(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public String getOrLoad(String key, Duration ttl, Supplier<String> load) {
        String cached = redis.opsForValue().get(key);
        if (cached != null) {
            return cached;
        }

        String value = load.get();
        if (value != null) {
            redis.opsForValue().set(key, value, ttl);
        }
        return value;
    }

    public void invalidate(String key) {
        redis.delete(key);
    }
}
```

상품 서비스에서 다음과 같이 호출한다. 이 예시에서 `findPriceAsString`은 DB에서 가격을 문자열로 읽는 메서드다.

```java
String key = "product:price:" + productId + ":v1";
String price = cacheAside.getOrLoad(
    key, Duration.ofMinutes(5),
    () -> productRepository.findPriceAsString(productId)
);
```

캐시 히트라면 `load.get()`에 도달하기 전에 반환하므로 DB 조회 함수는 실행되지 않는다. 가격 변경이 커밋된 뒤에는 같은 키로 `cacheAside.invalidate(key)`를 호출한다.

> [!warning] 예제의 범위
> 기본 조회와 삭제 흐름만 구현했다. 동시 요청 결합, 장애 시 우회, 커밋 이후 삭제 호출과 재시도는 포함하지 않았다. Redis 오류는 호출자에게 전파된다. 5분은 실습용 예시다.

### 실습으로 확인할 내용

아래 결과는 실행 전 예상이다. 테스트 환경에서 상품 42의 가격 키만 삭제한 뒤 SQL 로그와 Redis 값을 함께 확인한다.

- [ ] **연속 조회** — TTL 안에 두 번 순서대로 조회한다. 가격 조회 SQL은 첫 요청에서만 실행되는지 확인한다.
- [ ] **가격 변경** — DB 가격을 9,000원으로 변경하고 커밋한다. 무효화 전후에 각각 조회해 10,000원과 9,000원이 표시되는지 비교한다.
- [ ] **삭제 실패** — 캐시 삭제를 생략해 실패 상황을 재현한다. 이전 가격이 언제까지 남고 TTL 만료 후 어떤 값이 적재되는지 확인한다.
- [ ] **동시 조회** — 빈 키에 여러 요청을 동시에 보내고 실제 DB 조회 횟수를 센다. 요청이 겹치는 정도에 따라 결과가 달라질 수 있다.

## Cache-Aside는 언제 선택할까?

같은 데이터를 반복해서 읽고, 첫 조회의 지연을 감수할 수 있으며, 데이터별로 적재와 만료 정책을 직접 정하고 싶을 때 적합하다. 조회가 드물거나 변경이 잦다면 캐시를 유지하는 비용이 더 클 수 있다.

상품 상세 화면의 설명과 결제 직전의 가격은 같은 상품에 속해도 최신성 요구가 다르다. **얼마나 자주 다시 읽는지, 이전 값을 얼마 동안 허용할 수 있는지, 캐시가 사라져도 DB가 버틸 수 있는지**를 데이터별로 판단하자.

## 참고 자료

- [Microsoft Learn · Cache-Aside의 동작과 무효화 순서](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
- [AWS · 지연 적재와 캐시 만료 전략](https://aws.amazon.com/caching/best-practices/)
- [Amazon Builders’ Library · 캐시 장애와 요청 결합](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
- [Spring Data Redis · ValueOperations API](https://docs.spring.io/spring-data/redis/docs/current/api/org/springframework/data/redis/core/ValueOperations.html)


