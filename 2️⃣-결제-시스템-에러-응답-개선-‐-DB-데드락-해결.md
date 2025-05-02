# 2. DB 데드락 해결: 다양한 기법 분석 및 최적화

앞서 코드 상에서 동기 처리 문제를 개선했으나, 성능 테스트를 진행했을 때 에러가 빈번히 발생했습니다.

원인을 분석해 본 결과, **재고 관리의 동시성을 처리하기 위해 사용하는 쓰기 락을 여러 트랜잭션이 동시에 요청하면서 데드락이 발생**하고 있었고, 이에 대한 별다른 조치가 없는 구조였습니다.

- 사용자 A: 상품 1 락 획득 → 상품 2 대기
- 사용자 B: 상품 2 락 획득 → 상품 1 대기

![데드락](https://github.com/user-attachments/assets/3df5f45c-a020-4e86-ab26-37e5094f73d7)

MySQL 공식 문서([InnoDB Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html))에서도 언급되듯, 비관적 락은 트랜잭션 간 동시성을 보장하지만 **락의 획득 순서가 엇갈리면 데드락이 발생할 수 있습니다.**

특히 우리 시스템처럼 **다건 주문이 일반적인 상황**에서는 이러한 데드락 충돌이 더욱 빈번하게 발생할 수 있어 개선이 필요했습니다.

---

## 방법 1 :  데드락 예방 - `SERIALIZABLE` 격리 수준 (결과적으로 부적절했던 접근)

```java
public class ApprovePaymentV2 implements ApprovePaymentStrategy {
    @Override
    public void approvePayment(Long pid, String token) {
        DefaultTransactionDefinition definition = new DefaultTransactionDefinition();
        definition.setIsolationLevel(TransactionDefinition.ISOLATION_SERIALIZABLE);
        TransactionStatus status = transactionManager.getTransaction(definition);
        try {
            // ...
            transactionManager.commit(status);
        } catch (Exception e) {
            transactionManager.rollback(status);
            throw e;
        }
        eventPublisher.publishEvent(new KakaoPayApproveEvent(payment, token, pid));
    }
}

```

트랜잭션 간 충돌을 방지하기 위해 가장 강력한 격리 수준인 `SERIALIZABLE`을 적용하면 **충돌 자체를 원천 차단할 수 있을 것이라는 기대**가 있었습니다.
또한, `PESSIMISTIC_WRITE` 사용 여부에 따라 데드락 빈도와 처리 성능에 차이가 있을 것이라 판단해 두 가지 케이스를 나눠 테스트했습니다.

그러나 실험 결과 분석 후 대부분은 **MySQL의 트랜잭션 처리 및 락 메커니즘에 대한 오해**에서 비롯된 잘못된 추론이었음을 깨닫는 시간이었습니다.

### 테스트 결과와 분석 전 오해를 짚고 넘어가기

테스트 결과는 제가 예상했던 것과는 다르게 데드락 문제는 해결되지 않았고,  `SERIALIZABLE`만 사용한 경우에는 오히려 데드락이 더 많이 발생했습니다.

테스트 중 발생한 데드락의 원인을 파악하기 위해 `SHOW ENGINE INNODB STATUS`를 통해 MySQL의 데드락 로그를 분석했습니다.

이 과정에서 `SERIALIZABLE` 격리 수준이 트랜잭션을 직렬로 하나씩 처리하는 것이 아니라, 병렬 처리되면서 내부적으로 Next-Key Lock을 통해 직렬화된 것처럼 보장한다는 사실을 확인했습니다.

또한, Next-Key Lock이 SELECT 시점부터 자동으로 설정되기 때문에 읽기 쿼리조차도 트랜잭션 간 락 경합에 의해 대기 상태로 빠질 수 있고, 이로 인해 전체 트랜잭션의 동시성이 크게 저하되는 현상이 발생했습니다.

즉, `SERIALIZABLE`은 데이터 일관성은 보장하지만, 락 획득 충돌이나 데드락 발생 가능성까지 방지해주지는 않으며, 오히려 더 큰 성능 저하 요인이 될 수 있다는 점을 확인할 수 있었습니다.

각 테스트 케이스별 데드락 발생 원인을 정리하면 이와 같습니다.

| 테스트 케이스 | 데드락 발생 여부 | 원인 |
| --- | --- | --- |
| `SERIALIZABLE`만 사용 | 발생함 | SELECT 시 Next-Key Lock → UPDATE 시 X 락 필요 → 락 충돌 |
| `SERIALIZABLE` + `PESSIMISTIC_WRITE` | 발생함 | 처음부터 X 락을 요청하지만, 락 획득 순서가 엇갈려 데드락 발생 |

---

### 데드락 발생 흐름: 읽기 락과 쓰기 락 사이의 데드락 발생,  X 락 충돌

앞서 실험 결과를 통해 각 테스트 케이스별 데드락 발생 유형을 정리했는데, 여기서는 실제 **트랜잭션 흐름**과 함께 **데드락이 발생하는 이유를 상세하게 분석하고자 합니다.**

### **1) `SERIALIZABLE`만 사용한 경우: S → X 락 요청 시 데드락 발생**

조회 시점에는 명시적으로 락을 걸지 않았지만, SERIALIZABLE 격리 수준에서는 Next-Key Lock(S Lock)을 자동으로 설정합니다. 이후 동일한 트랜잭션 내에서 UPDATE가 발생하면, 기존에 획득한 공유 락 위 외에 같은 레코드에 대해 배타 락(X Lock)을 추가로 요청하게 되며, 다른 트랜잭션이 해당 레코드를 이미 공유 락으로 보유 중이라면 데드락이 발생합니다.

**트랜잭션 흐름 시나리오:**

```java
트랜잭션 A: SELECT * FROM inventory WHERE id = 10;
           → 공유 Next-Key Lock(S Lock) 획득

트랜잭션 B: SELECT * FROM inventory WHERE id = 10;
           → 동일 공유 Next-Key Lock 획득

트랜잭션 A: UPDATE inventory SET stock = stock - 1 WHERE id = 10;
           → X Lock 요청 → B가 S Lock 보유 중이므로 대기

트랜잭션 B: UPDATE inventory SET stock = stock - 1 WHERE id = 10;
           → A가 S Lock 보유 중이므로 대기

→ **서로의 락이 해제되기를 기다리는 순환 대기 발생**
→ **데드락 발생**
```

**핵심 정리**

- `SERIALIZABLE`에서 SELECT만 해도 레코드 + 갭에 대한 공유 Next-Key Lock(S Lock) 이 설정됩니다**
- 이후 같은 트랜잭션에서 UPDATE를 시도하면, 해당 레코드에 대해 배타적 락(X Lock) 을 새로 요청하게 됩니다.
- 이때 다른 트랜잭션이 해당 공유 락을 보유 중이라면, 서로 락 해제를 기다리는 데드락 이 발생할 수 있습니다.

---

### 2) `SERIALIZABLE` + `PESSIMISTIC_WRITE` 사용 – **X 락 충돌에 의한 데드락**

이 경우에는 FOR UPDATE를 사용하여 **SELECT 시점에 이미 해당 레코드에 대한 배타적 락(X Lock)**을 명시적으로 획득합니다.

하지만 기존과 같이 여러 row에 접근하는 트랜잭션 간에 락을 획득하는 순서가 엇갈릴 경우에는 상호 대기 상태로 인한 데드락이 발생할 수 있습니다.

**트랜잭션 흐름 시나리오:**

```java
트랜잭션 A: SELECT * FROM inventory WHERE id = 10 FOR UPDATE;
           → id=10에 대해 X Lock 획득

트랜잭션 B: SELECT * FROM inventory WHERE id = 20 FOR UPDATE;
           → id=20에 대해 X Lock 획득

트랜잭션 A: SELECT * FROM inventory WHERE id = 20 FOR UPDATE;
           → B의 X Lock 때문에 대기

트랜잭션 B: SELECT * FROM inventory WHERE id = 10 FOR UPDATE;
           → A의 X Lock 때문에 대기

→ 서로가 상대 트랜잭션의 락 해제를 기다리며 데드락 발생 
```

**핵심 정리**

- PESSIMISTIC_WRITE를 통해 처음부터 X 락을 획득하므로 SELECT → UPDATE 시 락 모드 변경 이슈는 없음
- 하지만 여러 row에 접근할 경우, 트랜잭션 간 락 획득 순서가 엇갈리면 기존과 같이 데드락 발생 가능

---

### `SERIALIZABLE` 격리 수준에 대한 오해와 실제 동작

테스트를 진행하며 가장 크게 오해했던 부분은 다음과 같습니다.

> "SERIALIZABLE은 트랜잭션을 순차적으로 하나씩 실행시켜 데드락이 발생하지 않도록 만든다."
>

하지만 이는 **MySQL InnoDB의 실제 동작 방식과는 다릅니다.**

MySQL에서의 `SERIALIZABLE`은 트랜잭션을 순차적으로 실행하는 것이 아니라, **락 기반 병렬 처리 구조를 통해 논리적으로 직렬로 실행되는 것처럼 보장**합니다.

아래는 당시의 오해와 실제 동작을 비교한 표입니다:

| 항목 | 오해 | 실제 (MySQL InnoDB 기준) |
| --- | --- | --- |
| 트랜잭션 처리 방식 | 트랜잭션을 순차적으로 실행 (직렬화) | 병렬 실행되며, 충돌은 **Next-Key Lock 등 락 기반 메커니즘**으로 제어 |
| SELECT 시 락 | 공유락(S Lock) | **Next-Key Lock** (레코드 + 갭 포함) |
| 팬텀 리드 방지 | 고려하지 않았음… | **Next-Key Lock**으로 팬텀 리드 방지 |
| SELECT 후 UPDATE | SELECT에서 락을 잡았기 때문에 이후 UPDATE가 안전하다고 판단함 | **추가적인 X 락 요청 시 충돌** → 타 트랜잭션과 교착 상태로 **데드락 발생 가능성 존재** |

---

### **테스트 결과와 분석**

![방법 2  격리 수준을 SERIALIZABLE로 변경 (어느 정도 성능상 안 좋은지 직접 확인해보고 싶음) ic10 vuser100 300s 200ms](https://github.com/user-attachments/assets/860aa9d7-e571-417e-87c7-4841eef88ac6)


`SERIALIZABLE` 격리 수준에서 재고 차감 트랜잭션이 수행되는 동안, 동일 테이블(`inventory`)에 접근하는 다른 트랜잭션(예: 주문 생성 API)의 **단순 조회(SELECT)** 쿼리들도 **Next-Key Lock에 의해 대기 상태**로 전환되는 현상이 발생했습니다.

이는 `READ COMMITTED`나 `REPEATABLE READ` 수준에서 허용되던 **스냅샷 읽기(Snapshot Read)** 와는 다르게, `SERIALIZABLE`에서는 **모든 SELECT 쿼리에도 락이 적용되기 때문**입니다.

즉, SELECT조차도 **락을 보유한 다른 트랜잭션의 커밋을 기다려야 하며**,

결과적으로 전체 시스템의 **트랜잭션 처리량이 감소하고 응답 지연**이 발생했습니다.

특히, `SERIALIZABLE`에서는 팬텀 리드를 방지하기 위해 **조회 시점에도 Next-Key Lock을 걸기 때문에**,

쓰기 트랜잭션뿐만 아니라 **단순 조회 요청조차도 병목 지점이 될 수 있습니다.**

### 결론

테스트를 통해 `SERIALIZABLE` 격리 수준은 다음과 같은 문제들을 확인할 수 있었습니다:

- 조회 트랜잭션도 락 대기 대상이 되며 전체 병렬 처리 성능이 급격히 저하
- 재고 차감 로직과 주문 생성 로직 간의 Next-Key Lock 경합 발생
- 그로 인해 **응답 지연, 트랜잭션 처리량 감소, 전체 시스템 성능 저하**가 나타남

특히, `SERIALIZABLE`은 격리 수준으로서 강력하긴 하나,

MySQL InnoDB에서는 **락 기반으로 동작하기 때문에 병렬성과 실시간 응답을 요구하는 시스템 환경에서는 과도한 제약으로 작용**했습니다.

이를 통해 다음과 같은 인사이트를 얻었습니다.

- **트랜잭션 격리 수준을 높이는 것이 곧 동시성 안전성의 해결책은 아니다**
- 락 충돌의 구조적 원인을 해결하지 않으면, 오히려 병목과 데드락이 더 빈번히 발생할 수 있다

따라서 현재 **셀렉트의 시스템 환경에서는 현실적인 선택이 아니라고 판단했으며**,

해당 실험은 오히려 **데이터베이스 락과 트랜잭션 격리 수준에 대한 이해를 더 깊게 할 수 있었던 과정**으로 남게 되었습니다.

---

## 방법 2 : 데드락 회피 (`productId` 정렬)

```java
public class ApprovePaymentV1 implements ApprovePaymentStrategy {
    @Override
    public void approvePayment(Long pid, String token) {
        TransactionStatus status = transactionManager.getTransaction(new DefaultTransactionDefinition());
        try {
            List<OrderItem> sortedOrderItems = orderItems.stream()
                .sorted(Comparator.comparing(OrderItem::getProductId))
                .toList();
            List<Inventory> deductedInventories = sortedOrderItems.stream()
                .map(orderItem -> inventoryRepository.findWithWriteLockByProductId(orderItem.getProductId())
                    .orElseThrow(...).deductStock(orderItem.getQuantity()))
                .toList();
            // ...
            transactionManager.commit(status);
        } catch (Exception e) {
            transactionManager.rollback(status);
            throw e;
        }
        eventPublisher.publishEvent(new KakaoPayApproveEvent(payment, token, pid));
    }
}

```

앞서 설명한 것처럼, 다중 상품 주문 시 서로 다른 트랜잭션이 동일한 리소스에 대해 **획득 순서가 엇갈릴 경우** 데드락이 발생할 수 있습니다.

이를 방지하기 위해 **재고 테이블의 productId의 순서를 정렬하여 락을 획득**하는 전략을 시도했습니다.

### **테스트 결과와 분석**

![방법 1  데드락에 대한 회피 방식 (정렬)  기아현상 발생 ic 10 200ms vuser 100 300s](https://github.com/user-attachments/assets/f4577b48-2db6-43e5-b9f4-1a379071235c)


일반적인 테스트 시나리오에서는 **락 정렬 전략을 적용한 이후 데드락은 발생하지 않았고**,

API 응답도 정상적으로 처리되는 것처럼 보였습니다.

하지만 해당 로직에 구조적인 문제점이 숨어있지는 않은지 더 깊게 분석하던 중, **MySQL 공식 문서**에서 다음과 같은 문장을 확인하게 되었습니다.

> "락 순서의 통일은 데드락을 방지하는 효과적인 방법이지만, 특정 리소스에 락 요청이 집중되면 병목이 발생할 수 있다."
>

이를 바탕으로 **특정 productId에 요청이 집중되는 시나리오를 구성해 성능 테스트를 다시 진행**해 보았습니다. 그 결과, 단기적인 안정성은 확보되었지만, **특정 상품(productId = 1)에 락이 몰리는 상황에서 병목이 발생하며 전체 응답 속도가 현저히 저하되고, 타임아웃 오류가 발생**하는 것을 확인했습니다.

### 문제점 분석

락 획득 순서를 `productId` 기준 오름차순으로 통일하는 전략은 데드락 방지에는 효과적입니다.

하지만 특히 **다건 주문이 많은 환경에서는 특정 상품에 락 요청이 집중되며 병목 현상**이 발생할 수 있습니다.

예를 들어, 아래와 같은 주문 상황을 가정해봅니다:

- 사용자 A: `productId = 1, 50, 100`
- 사용자 B: `productId = 1, 100`
- 사용자 C: `productId = 1, 50`
- 사용자 D: `productId = 1`

이 경우 모든 트랜잭션은 `1 → ... → 100` 순서로 락을 요청하게 되며, `productId = 1`은 선두에서 가장 먼저 접근되는 락 병목 지점(Hotspot)이 됩니다.

![타임아웃](https://github.com/user-attachments/assets/fe4c3c1a-59b9-41ce-9a0d-b2448a6fb391)


**결과적으로:**

- `productId = 1`이 점유된 상태라면, 이후의 상품들에 대한 락 요청도 차단됨
- 전체 트랜잭션은 대기 상태에 빠지고, 결국 응답 타임아웃 발생 가능
- 중요한 점은, 이 타임아웃은 단순한 락 경합에 의한 병목(Bottleneck)이라는 점입니다. (락이 결국에는 풀리므로 “기회가 아예 없는” 기아 상태와는 다릅니다.)

**분석 및 보충**:

락 획득 순서를 `productId` 오름차순으로 정렬해 데드락을 방지했습니다.

그러나 낮은 `productId`에 락이 집중되며 기아 현상이 발생했고, 테스트에서 타임아웃으로 비정상 응답이 확인되었습니다.

### 결론

`productId` 기준으로 락 획득 순서를 정렬하는 전략은 **트랜잭션 간 자원 접근 순서를 통일하여 데드락을 방지하는 데는 효과적**입니다.

하지만 그 과정에서 **특정 상품에 락 요청이 몰리면서 락 병목 현상이 발생**하고,

이로 인해 전체 트랜잭션 처리 흐름이 지연되거나 응답 타임아웃이 발생하는 문제가 나타났습니다.

즉, 데드락은 방지했지만, 오히려 락 병목으로 인한 성능 저하 문제가 새롭게 발생하여 **현재 상황에서는 적합하지 않다고 판단했습니다.**

---

## 방법 3 : 데드락 회복 - (재시도 로직 추가)

```java
public class ApprovePaymentV3 implements ApprovePaymentStrategy {
    public static final int MAX_RETRIES = 3;
    @Override
    public void approvePayment(Long pid, String token) {
        int retries = MAX_RETRIES;
        Payment payment = null;
        while (retries > 0) {
            TransactionStatus status = transactionManager.getTransaction(new DefaultTransactionDefinition());
            try {
                // ...
                transactionManager.commit(status);
                break;
            } catch (Exception e) {
                transactionManager.rollback(status);
                retries--;
                if (retries == 0) throw new CommonException(BError.INTERNAL_SERVER_ERROR, "최대 재시도 초과");
                Thread.sleep(100);
            }
        }
        eventPublisher.publishEvent(new KakaoPayApproveEvent(payment, token, pid));
    }
}

```

이 방식은 데드락을 사전에 방지하지 않고, **데드락이 발생했을 때 이를 감지하고 자동으로 재시도**하도록 구현하여  즉, 데드락을 예방하기보다 탐지 후 회복하는 방식을 시도했습니다.

MySQL의 데드락 처리 방식은 내부적으로 `undo log`를 기반으로 **롤백 비용이 가장 적은 트랜잭션 하나를 선택해 Deadlock Exception을 발생시키고, 나머지는 유지**하는 방식입니다.

이를 기반으로, 롤백된 트랜잭션이 **즉시 다시 시도하도록 설계**하면 대부분의 데드락은 자동으로 복구가 가능합니다.

해당 전략은 다음과 같은 장점이 있습니다:

- **단순 구현**: 락 순서 정렬 등의 추가 로직 없이 간단하게 적용 가능
- **복구 기반 안정성 확보**: 데드락 발생률이 낮을 경우 가장 효율적
- **재시도 횟수 제한으로 무한 루프 방지**

### 테스트 결과와 분석

![방법 3  데드락 발생 시 재시도 로직 추가 ic10 200ms vuser100 300s](https://github.com/user-attachments/assets/7e8f9094-dfb0-464f-8ae8-808091ffcca4)


테스트 결과, **일시적인 데드락이 발생하더라도 대부분 재시도를 통해 정상 처리**되었고,

성능 저하도 `SERIALIZABLE` 전략이나 `락 정렬 방식` 대비 매우 낮은 수준으로 측정되었습니다.

다만, 트랜잭션 충돌이 반복적으로 발생할 경우 **재시도 횟수 초과로 인한 실패 가능성**도 존재하므로,

트래픽이 급격히 증가하는 시간대에는 예외 로그 모니터링이 중요하다고 판단했습니다.

더불어 현재 테스트 시나리오에서는 에러가 0으로 데드락 문제를 해결하는 결과를 보였습니다.

### 결론

재시도 기반 데드락 회복 전략은 현재 우리의 상황(**락 경합 상황)에서 가장 현실적이고 효율적인 대응 방식**이라고 판단했습니다.

특히 셀렉트와 같이 실시간 결제가 발생하고, 사용자 행동이 예측 불가능한 상황에서는

락 순서 강제보다는 **최소한의 롤백 비용으로 빠르게 복구하는 접근**이 더 실용적이라고 생각했습니다.

---

## DB 데드락 해결 : 최종 결론

여러가지 방법을 시도하고 테스트하면서 **MySQL InnoDB 환경에서의 데드락 발생 원인과 해결 방안**을 다양한 관점에서 분석해보았습니다.

각 접근 방식은 다음과 같은 특징과 한계를 드러냈습니다:

| 접근 방식 | 요약 | 한계 |
| --- | --- | --- |
| `SERIALIZABLE` 격리 수준 적용 | 트랜잭션 간 충돌을 락으로 강하게 제어 | 조회까지 락 대기 → 성능 저하 심각 |
| 락 획득 순서 정렬 (productId 정렬) | 데드락 원인인 순환 대기 제거 | 특정 자원 집중 시 병목 현상 발생 |
| 재시도 기반 회복 전략 | 데드락 발생 시 롤백 후 자동 복구 | 반복 충돌 시 예외 발생 가능성 존재 |

이러한 테스트를 통해 얻은 주요 인사이트는 다음과 같습니다:

- **트랜잭션 격리 수준을 높인다고 해서 동시성 문제가 자동으로 해결되지는 않는다.**
- **락 충돌의 구조적 원인을 해결하지 않으면 성능 저하와 데드락은 반복된다**
- **데드락 자체를 완전히 없애는 것보다, 발생했을 때 빠르게 회복하는 전략이 더 현실적일 수 있다**

결론적으로, **우리의 셀렉트처럼 이커머스 서비스 환경**처럼 **실시간 응답성과 높은 동시 처리량이 중요한 시스템**에서는:

- `SERIALIZABLE`이나 락 정렬 방식은 **과도한 성능 저하나 병목을 유발할 수 있고**,
- 반면, **재시도 기반 회복 전략은 최소한의 코드 수정으로 실질적인 안정성을 확보**할 수 있다는 점에서 가장 적합했습니다.

> 📌 해당 추가적인 성능 개선에 대한 해결 과정은
> **다음 글에서 자세히 다룰 예정입니다.** <br/>
> [[성능개선] 결제 시스템 장애 해결기 - 3. 분산 락의 한계와 Redis 기반 재고 관리를 통한 성능 개선](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9E%A5%EC%95%A0-%ED%95%B4%EA%B2%B0%EA%B8%B0-%E2%80%90-3.-%EB%B6%84%EC%82%B0-%EB%9D%BD%EC%9D%98-%ED%95%9C%EA%B3%84%EC%99%80-Redis-%EA%B8%B0%EB%B0%98-%EC%9E%AC%EA%B3%A0-%EA%B4%80%EB%A6%AC%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0) <br>