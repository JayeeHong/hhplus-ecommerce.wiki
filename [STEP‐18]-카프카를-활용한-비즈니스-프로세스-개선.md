## **1. 시스템 구성 개요**
### 목적
- 선착순 쿠폰 발급 요청을 동시성 이슈 없이 정확하게 처리
- 대량 트래픽/이벤트에 대한 확장성, 장애 발생시 데이터 유실 방지
- 실패 및 예외 상황에 대한 DLQ(Dead Letter Queue) 체계적 운영

### 구성도

```
+-----------------+       +------------------+      +-----------------------+      +-----------------+
|     Client      |       |   API Server     |      |      Kafka Broker     |      |    Consumer     |
| (Web/Mobile)    |-----> |(Producer 역할)   |----> | (coupon-issue-request)|----> | (Coupon Service)|
+-----------------+       +------------------+      +-----------------------+      +-----------------+
                                                                   |
                                                                   |
                                                    +-----------------------------+
                                                    |      DLQ Topic              |
                                                    |(coupon-issue-request-dlq)   |
                                                    +-----------------------------+
                                                                   |
                                                           +---------------+
                                                           | DLQ Consumer  |
                                                           | (Ops/재처리)  |
                                                           +---------------+


```

---

## **2. 비즈니스 시퀀스 다이어그램**
```mermaid
sequenceDiagram
    participant U as User
    participant C as UserCouponAPI (Producer)
    participant K as Kafka
    participant S as UserCouponConsumer (Consumer)
    participant D as DB/Redis
    participant Q as DLQConsumer

    U->>C: POST /api/v1/users/{id}/coupons/publish
    C->>K: Publish(UserCouponPublishedEvent)
    K->>S: Consume(UserCouponPublishedEvent)
    S->>D: (트랜잭션) 선착순/중복 발급 체크 & 처리
    alt 정상 처리
        S->>U: (비동기 알림/조회) 쿠폰 발급 결과
    else 실패(예외 발생)
        S->>K: Publish to DLQ (coupon-publish-request-dlq)
        K->>Q: Consume from DLQ
        Q->>Ops: 장애 알림/수동 or 자동 재처리
    end
```

---

## **3. Kafka 구성 및 주요 토픽**

| 토픽명                      | 역할                           | Consumer Group         |
| ------------------------ | ---------------------------- | ---------------------- |
| coupon-publish-request     | 쿠폰 발급 요청 처리(메인)              | coupon-issue-group     |
| coupon-publish-request-dlq | 처리 실패 메시지(Dead Letter Queue) | coupon-issue-dlq-group |

### Producer (API 서버)

* `/api/v1/users/{id}/coupons/publish` → `coupon-publish-request` 토픽에 이벤트 발행
* **Key**: couponId, **Value**: UserCouponPublishedEvent 객체

### Consumer (쿠폰 발급 서비스)

* `coupon-publish-request` 구독
* 비즈니스 처리 실패시(재시도 후에도) `coupon-publish-request-dlq`로 메시지 이동

### DLQ Consumer (운영툴, 자동화, 알림)

* `coupon-publish-request-dlq` 구독, Slack/운영자 알림 및 재처리

---

## **4. 장애 및 DLQ 처리 방안**

### 장애/실패 케이스

* **쿠폰 소진**
* **중복 발급**
* **DB/Redis 장애**
* **코드상 예외/버그**

### DLQ 운영 시나리오

| 단계           | 설명                                        |
| ------------ | ----------------------------------------- |
| 1. 실패 메시지 감지 | Consumer에서 예외 발생 → DLQ 토픽으로 메시지 전송        |
| 2. 운영 알림     | DLQ Consumer에서 Slack/메일/운영콘솔로 장애 상황 자동 알림 |
| 3. 장애분석/통계   | DLQ 메시지 저장, 장애 원인별 통계(소진/중복/시스템 장애 등)     |
| 4. 재처리       | 일시적 장애는 자동/수동 재전송. 데이터 오류 등은 운영자 직접 수정    |
| 5. 이력관리      | DLQ 메시지는 장기 보관(S3, DB 등) 및 장애 이력 데이터로 활용  |

---

## **5. 주요 코드/설정 예시**

```java
// KafkaListener(Consumer)
@KafkaListener(topics = "user-coupon-publish-request", groupId = "user-coupon-publish-group")
@Transactional
public void consume(ConsumerRecord<String, CouponIssueRequest> record) {
    try {
        // 쿠폰 발급
    } catch (Exception e) {
        // DLQ로 전송
        kafkaTemplate.send("coupon-issue-request-dlq", record.key(), record.value());
        log.error("쿠폰 발급 실패. DLQ 전송. error={}", e.getMessage());
    }
}
```

---

## **6. 운영 및 모니터링**

* Kafka 토픽/파티션/오프셋 모니터링(Grafana, Prometheus 등)
* DLQ 메시지에 장애 원인, 처리이력 포함하여 로그 남김
* 장애 통계 리포트, 자동 알림/재처리 등 운영툴 연동

---

## **7. 기대 효과**

* 고트래픽 선착순 쿠폰 발급에서도 오버발급/중복 없는 신뢰성
* 장애/예외 상황 발생 시 데이터 유실 없는 체계적 관리
* 장애/운영 효율성 및 품질 관리(통계, 자동화, 이력 추적 등)

---