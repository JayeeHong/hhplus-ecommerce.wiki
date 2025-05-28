## 1. Kafka란?

**Apache Kafka**는 대용량의 실시간 데이터 스트림을 처리하고 관리하는 분산 메시지 큐 시스템(Distributed Streaming Platform)입니다.

비동기식으로 데이터를 안전하게 전송, 저장, 처리할 수 있으며, **실시간 로그 수집, 데이터 파이프라인, 이벤트 소싱, 실시간 분석** 등에 폭넓게 사용됩니다.

---

## 2. Kafka의 핵심 구성요소

### 2.1 Broker

- **Broker(브로커)**는 Kafka 서버 인스턴스를 의미합니다.
- 카프카 클러스터는 여러 개의 브로커로 구성될 수 있습니다.
- 각 브로커는 하나 이상의 **파티션(Partition)**을 저장하고 관리합니다.
- 클라이언트(Producer/Consumer)는 브로커에 접속하여 메시지를 주고받음.
- 브로커는 데이터의 영속성과 내구성을 보장하며, 장애 발생 시 리더 선출 및 데이터 복구 기능 제공.

**예시**:

브로커 3대(서버 3대)로 구성된 카프카 클러스터가 있을 수 있음.

---

### 2.2 Topic

- **Topic(토픽)**은 데이터가 저장되고 전달되는 논리적인 분류 단위.
- 카프카에서 모든 데이터(메시지)는 특정 토픽에 속함.
- 토픽은 로그 파일과 비슷하게, 새로운 메시지는 맨 뒤에 추가되고, 각 메시지는 고유한 오프셋(offset)을 가짐.
- 여러 Producer가 동일 토픽에 메시지를 보낼 수 있고, 여러 Consumer가 같은 토픽의 데이터를 읽을 수 있음.

**예시**:

`order-created`, `user-signup`, `payment-log` 등 비즈니스 이벤트별로 토픽을 운영.

---

### 2.3 Partition

- **Partition(파티션)**은 토픽을 실제로 분산 저장하는 물리적 단위.
- 하나의 토픽은 여러 개의 파티션으로 분할할 수 있음.
- 각 파티션은 메시지 순서를 보장(파티션 내 offset 순서 유지), **토픽 레벨에서는 순서 보장 없음**.
- 파티션 개수만큼 읽기/쓰기 부하를 여러 브로커로 분산 가능 → **확장성(Scalability) 제공**.
- 파티션에는 리더(Leader)와 팔로워(Follower)가 존재.
    
    리더가 실제 읽기/쓰기 처리 담당, 팔로워는 리더의 데이터를 복제.
    

**예시**:

`order-created` 토픽을 3개의 파티션으로 분할해서 3대 브로커에 분산 저장.

---

### 2.4 Producer

- **Producer(프로듀서)**는 Kafka에 데이터를 보내는 클라이언트 역할.
- 메시지를 특정 토픽(그리고 파티션)에 발행(publish)함.
- 파티셔닝(Partitioning) 전략에 따라 메시지가 어느 파티션에 들어갈지 결정(라운드로빈, 키 기반 등).
- 전송 방식에 따라 at most once, at least once, exactly once delivery를 지원.

**예시**:

주문 생성 API 서버가 주문 발생 시 `order-created` 토픽으로 메시지를 보냄.

---

### 2.5 Consumer

- **Consumer(컨슈머)**는 Kafka에서 데이터를 읽는(소비하는) 클라이언트 역할.
- 하나 또는 여러 토픽(혹은 파티션)의 메시지를 구독하여 가져감.
- 컨슈머 그룹(Consumer Group)으로 묶여 다수의 컨슈머가 파티션을 분담해서 읽을 수 있음 → **스케일 아웃**.
- 오프셋(offset) 관리 방식에 따라, 이어서 읽기/재처리 등 유연하게 동작 가능.

**예시**:

정산 시스템이 `order-created` 토픽의 메시지를 읽어 신규 주문 건을 처리.

---

### 2.6 Consumer Group

- 여러 컨슈머를 **컨슈머 그룹**으로 묶어서 동작시키는 개념.
- 한 컨슈머 그룹 내에서는 각 파티션의 메시지를 단 한 컨슈머만 읽음(파티션 단위 분담).
- 서로 다른 그룹에서는 같은 메시지를 독립적으로 읽어갈 수 있음.
- 장애 복구(Consumer down) 시 다른 컨슈머가 파티션을 자동 인계.

**예시**:

실시간 분석, 통계 집계 등 여러 그룹이 동일 토픽의 메시지를 별도로 소비할 때.

---

### 2.7 Zookeeper (최근엔 KRaft로 대체 중)

- 카프카의 클러스터 관리 및 브로커 상태, 리더 선출 등을 위해 ZooKeeper를 사용(최근에는 Zookeeper 없는 KRaft 모드로 전환 중).
- 클러스터 내의 메타데이터, 파티션 리더 선출, 브로커 장애 감지 등 담당.

---

## 3. 주요 흐름 요약

```
[Producer] → [Kafka Broker (Topic/Partition)] → [Consumer Group]

```

- Producer가 메시지를 특정 토픽(파티션)에 전송
- Kafka Broker가 메시지 저장 및 분산 관리
- Consumer가 토픽(파티션)으로부터 메시지 읽기

---

## 실습

- docker-compose.yml
```
version: '3.8'

services:
  kafka:
    image: bitnami/kafka:latest
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      - KAFKA_CFG_NODE_ID=1
      - KAFKA_CFG_PROCESS_ROLES=broker,controller
      - KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=1@kafka:9093
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092
      - KAFKA_CFG_CONTROLLER_LISTENER_NAMES=CONTROLLER
      - KAFKA_CFG_LOG_DIRS=/bitnami/kafka/data
      - ALLOW_PLAINTEXT_LISTENER=yes
```
- 실행
```
docker-compose up -d
```
![image](https://github.com/user-attachments/assets/ad3cfac5-88d1-4446-bcca-5931978a0a22)
- 토픽 만들기 / 확인
```
docker exec kafka kafka-topics.sh --bootstrap-server localhost:9092 --create --topic test --partitions 1 --replication-factor 1
docker exec kafka kafka-topics.sh --bootstrap-server localhost:9092 --list
```
![image](https://github.com/user-attachments/assets/518f6efc-4c48-4493-9639-ff0154b29f55)
- Producer, Consumer 실행
```
-- Producer
docker exec -it kafka kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test

-- Consumer(Producer와 다른 창에서 실행)
docker exec -it kafka kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
```
![image](https://github.com/user-attachments/assets/c90352e7-99ec-4b1e-bd79-21b4a19e6a01)
- 카프카 컨테이너 중지
```
docker-compose down
```
![image](https://github.com/user-attachments/assets/591c888d-b1f1-4610-b853-b1d3b93d23df)
- (참고) 자주 쓰는 도커 명령
```
-- 컨테이너 로그 보기
docker logs kafka
-- 컨테이너 내부 접속
docker exec -it kafka /bin/bash
```