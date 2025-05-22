## 1. 프로젝트 구조 및 도메인 파악 (AS-IS)
### 1.1 주요 도메인 목록

- **회원(Member)**
- **회원잔고(Balance)**
- **주문(Order)**
- **결제(Payment)**
- **상품(Product)**
- **상품순위(Rank)**
- **쿠폰(Coupon)**

### 1.2 현재 코드 구조

```
...
interfaces
domain
 ├── user
 │    ├── User.java
 │    ├── UserService.java
 │    └── UserRepository.java
 ├── balance
 │    ├── Balance.java
 │    └── BalanceService.java
 ├── product
 ├── order
 ├── payment
 ├── coupon
 └── rank
 application
 infrastructure
...
```

- **도메인별로 폴더가 구분**되어 있고, Service/Repository/Entity 클래스가 한 프로젝트 안에 위치
- DB는 하나, 트랜잭션도 단일 서비스 내에서 관리

---

## 2. 도메인의 관심사 분리
### 2.1 AS-IS (모놀리식)

- 모든 도메인이 **하나의 프로젝트/DB에 종속**되어 있고,
- Service → Repository 직접 호출(내부 메서드 호출)
- 트랜잭션 경계가 명확히 분리되지 않고 서비스 내부에서 관리

### 2.2 TO-BE (MSA)

- 도메인별로 **서로 다른 서비스로 분리**
- 서비스 간 통신은 **REST API, gRPC, 메시지 브로커(예: Kafka)** 활용
- 각 서비스는 **독립적인 DB**를 소유
- **경계가 명확한 트랜잭션, 이벤트 기반 처리** 필요

### 관심사별 서비스 분리

| 도메인 | 마이크로서비스명 | 담당 역할 |
| --- | --- | --- |
| 회원 | member-service | 회원 정보, 인증, 회원 관리 |
| 회원잔고 | balance-service | 회원별 잔고, 충전/차감/이력 |
| 상품 | product-service | 상품 등록/수정/조회, 재고 관리 |
| 주문 | order-service | 주문 생성, 주문 내역 |
| 결제 | payment-service | 결제 처리, 결제 상태 관리 |
| 쿠폰 | coupon-service | 쿠폰 발급, 사용, 이력 관리 |
| 순위 | rank-service | 상품/회원 랭킹 집계, 조회 |

---

## 3. 배포 단위 결정
- **서로 강하게 연관된 도메인**은 하나의 서비스로 묶을 수 있음
- 하지만, 보통 `회원`/`회원잔고`, `주문`/`결제`/`쿠폰`/`상품` 등은 각자 **서로 다른 배포 단위**로 나누는 것이 이상적

### 묶어서 관리할 수 있는 배포 단위

- **회원 + 회원잔고:** 회원의 잔고 정보가 회원정보에 영향을 끼치는 경우 함께 배포하고, 그렇지 않다면 각각 독립 배포합니다.
- **주문 + 결제:** 결제 시스템이 외부(예: PG사)와 연동되는 경우 분리할 수도 있지만, 보통 주문 후 결제 처리가 일어나기 때문에 묶어서 배포합니다.
- **쿠폰:** 독립 배포합니다.
- **상품:** 독립 배포합니다.
- **상품순위:** 독립 배포합니다.

---

## 4. MSA 전환 시 예상 문제점과 해결책 (트랜잭션/이벤트 관리)
### 4.1 문제점

- **분산 트랜잭션 불가:** 서비스 간 DB 트랜잭션을 한 번에 커밋/롤백 불가
- **데이터 정합성 이슈:** 하나의 서비스 장애로 전체 비즈니스 흐름이 깨질 수 있음
- **이벤트/비동기 처리:** 순서, 중복처리, 실패복구 등의 문제 발생
- **운영 복잡성 증가:** 서비스 개별 배포/모니터링/로깅 등 관리포인트 증가

### 4.2 해결책

- **Saga 패턴(보상 트랜잭션):** 각 단계별로 실패 시 복구 로직 구현
- **이벤트 기반 아키텍처:** Kafka 등으로 상태변경 이벤트 전파
- **최종 일관성(Eventually Consistent):** 동기화보다 상태 합의에 집중
- **Idempotent 설계:** 이벤트/명령 중복처리에 안전한 구조

---

## 5. 이벤트 트랜잭션 관리
### 5.1 동기 호출

- REST API 간 동기 호출 (간단하지만 장애 전파 가능성 있음)

### 5.2 비동기 이벤트

- 주문 생성 후 결제/쿠폰/재고 차감 등을 **비동기 이벤트**로 분리
- Kafka, RabbitMQ 등으로 **이벤트 발행 및 구독**

### 5.3 코드 예시 (AS-IS → TO-BE)

### [AS-IS] (모놀리식)

`OrderService`에서 직접 Balance/Payment/쿠폰/상품을 서비스 메서드로 호출

```java
public void orderPayment(OrderCriteria.OrderPayment criteria) {

    // 1. 주문 생성
    Order order = orderService.createOrder(orderCommand);

    // 2. 잔고 차감
    balanceService.useBalance(criteria.toBalanceCommand(order.getTotalPrice()));
    // 3. 쿠폰 사용
    usableCoupon.ifPresent(c -> userCouponService.useUserCoupon(c.getUserCouponId()));
    // 4. 재고 감소
    productService.decreaseStock(criteria.toProductCommand());
    // 5. 결제 처리
    paymentService.pay(criteria.toPaymentCommand(order));
    // 6. 주문 상태 처리
    orderService.paidOrder(order.getOrderId());
}

```

- **트랜잭션 롤백도 한 번에 가능**

### [TO-BE] (MSA)

- 서비스간 동기/비동기 호출, 각 서비스에서 개별 트랜잭션 관리
- Saga/이벤트 기반(아래는 비동기 이벤트 방식 예시)

### **Step 1. 주문 생성 → 주문 서비스**

```java
// 주문 서비스 내부 (OrderService)
public String createOrder(OrderRequest request) {
    Order order = orderRepository.save(new Order(...));
    // 주문 생성 이벤트 발행
    orderEventPublisher.publish(new OrderCreatedEvent(order.getId(), request));
    return order.getId();
}

```

### **Step 2. 주문 생성 이벤트 → 잔액 차감 요청 (Balance Service에서 이벤트 구독)**

```java
// 잔액 서비스 (BalanceService)
@KafkaListener(topics = "order.created")
public void onOrderCreated(OrderCreatedEvent event) {
    // 주문 금액만큼 차감 시도
    try {
        balanceService.useBalance(event.getUserId(), event.getAmount());
        // 성공 시, 잔액 차감 성공 이벤트 발행
        balanceEventPublisher.publish(new BalanceUsedEvent(event.getOrderId(), event.getUserId(), event.getAmount()));
    } catch (NotEnoughBalanceException e) {
        // 실패 시, 주문 실패 이벤트 발행
        orderEventPublisher.publish(new OrderFailedEvent(event.getOrderId(), "잔액 부족"));
    }
}

```

### **Step 3. 잔액 차감 성공 → 쿠폰 사용 요청 (Coupon Service에서 이벤트 구독)**

```java
// 쿠폰 서비스 (CouponService)
@KafkaListener(topics = "balance.used")
public void onBalanceUsed(BalanceUsedEvent event) {
    try {
        if (event.hasCoupon()) {
            couponService.useCoupon(event.getCouponId());
            // 쿠폰 사용 성공 이벤트 발행
            couponEventPublisher.publish(new CouponUsedEvent(event.getOrderId(), event.getCouponId()));
        } else {
            // 쿠폰 없으면 다음 단계로 바로 진행
            couponEventPublisher.publish(new CouponUsedEvent(event.getOrderId(), null));
        }
    } catch (CouponInvalidException e) {
        // 실패 시, 보상 트랜잭션(잔액 복구) 이벤트 발행
        balanceEventPublisher.publish(new BalanceRestoreEvent(event.getOrderId(), event.getUserId(), event.getAmount()));
        orderEventPublisher.publish(new OrderFailedEvent(event.getOrderId(), "쿠폰 사용 실패"));
    }
}

```

### **Step 4. 쿠폰 사용 성공 → 상품 재고 차감 요청 (Product Service에서 이벤트 구독)**

```java
// 상품 서비스 (ProductService)
@KafkaListener(topics = "coupon.used")
public void onCouponUsed(CouponUsedEvent event) {
    try {
        productService.decreaseStock(event.getOrderId(), event.getProductId(), event.getQuantity());
        productEventPublisher.publish(new ProductStockDecreasedEvent(event.getOrderId()));
    } catch (OutOfStockException e) {
        // 실패 시, 보상 트랜잭션(잔액/쿠폰 복구) 이벤트 발행
        // ...
    }
}

```

### **Step 5. 상품 재고 차감 성공 → 결제 요청 (Payment Service에서 이벤트 구독)**

```java
// 결제 서비스 (PaymentService)
@KafkaListener(topics = "product.stock.decreased")
public void onProductStockDecreased(ProductStockDecreasedEvent event) {
		try {
			paymentService.pay(event.getOrderId(), ...);
	    paymentEventPublisher.publish(new PaymentCompletedEvent(event.getOrderId()));
		} catch (Exception e) {
			// 실패 시 주문의 상태 결제 실패
		}    
}

```

### **Step 6. 결제 처리 성공 → 외부 데이터 플랫폼에 주문 정보 전송 (Order Service에서 이벤트 구독)**

```jsx
// 주문 서비스 (OrderService)
@KafkaListener(topics = "order.paid")
public void onOrderPaid(PaymentCompletedEventevent) {
		try {
			orderService.paidOrder(...); // 주문의 상태 값 처리
			// 외부 데이터 플랫폼에 주문 전송
		} catch (Exception e) {
			// 실패 시 ?
		}    
}
```
