# Kafka Consumer Offset & Commit

> 작성일: 2026-12-27

## 1. 개요

Offset은 Kafka Partition 내에서 메시지의 위치를
나타내는 논리적인 번호이다.

Commit은 Consumer Group이 다음에 읽을 Offset을
Kafka에 저장하는 과정이다.

Kafka는 Consumer Group, Topic, Partition 단위로
Offset을 관리한다.

## 2. Offset Commit 동작 구조

<img src="images/offset-commit-architecture.png" alt="Kafka Offset Commit 동작 구조" width="780" />

- Consumer: Offset Commit 요청
- Group Coordinator: Offset 관리 및 저장
- __consumer_offsets: 커밋된 Offset을 저장하는 내부 Topic

Offset Commit은 원본 메시지를 삭제하는 동작이 아니다.

### Offset Commit 예제

| Offset | 처리 상태 |
|---|---|
| 100 | 완료 |
| 101 | 완료 |
| 102 | 완료 |
| 103 | 미처리 |

102번까지 처리한 경우 Commit Offset은 103이다.

Consumer가 재시작하면 일반적으로
103번 Offset부터 소비를 시작한다.

## 3. Pull vs Polling

Pull은 Consumer가 Broker에 데이터를 요청하는 방식이다.

Polling은 Consumer가 반복적으로 데이터를 확인하고
가져오는 동작이다.

Kafka는 Pull 기반 메시징 시스템이며,
Consumer는 poll()을 반복 호출하여 데이터를 소비한다.

```java
while (true) {
    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

    for (ConsumerRecord<String, String> record : records) {
        process(record);
    }
}
```

poll() 호출마다 Broker에 새로운 Fetch 요청을
보내는 것은 아니다.

Consumer 내부 버퍼에 저장된 데이터를 반환할 수도 있다.

## 4. Auto Commit vs Manual Commit

### Auto Commit

```java
props.put("enable.auto.commit", true);
props.put("auto.commit.interval.ms", 5000);
```

Consumer가 소비 위치를 주기적으로 자동 커밋한다.

장점:
- 구현이 간단하다.
- Offset Commit을 직접 관리하지 않아도 된다.

단점:
- 실제 메시지 처리 성공 여부를 확인하지 않는다.
- 장애 발생 시 중복 처리 또는 처리 누락이 발생할 수 있다.

### Manual Commit

```java
props.put("enable.auto.commit", false);
```

메시지 처리 완료 후 개발자가 직접 Offset을 커밋한다.

```java
while (true) {
    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

    for (ConsumerRecord<String, String> record : records) {
        process(record);
    }

    consumer.commitSync();
}
```

장점:
- 메시지 처리 완료 시점에 맞춰 커밋 가능
- Offset 관리 및 장애 대응에 유리

단점:
- 구현 복잡도 증가
- Commit 요청에 따른 오버헤드
- 처리 완료 후 Commit 이전에 장애가 발생하면 중복 처리

위 예제는 poll()로 반환된 모든 메시지가
성공적으로 처리된 경우에만 커밋하는 구조이다.

## 5. commitSync vs commitAsync

| 구분 | commitSync | commitAsync |
|---|---|---|
| 방식 | 동기 | 비동기 |
| 응답 대기 | O | X |
| 실패 확인 | 예외 처리 | Callback |
| 처리량 | 상대적으로 낮음 | 상대적으로 높음 |
| 구현 복잡도 | 낮음 | 상대적으로 높음 |

### commitSync

```java
consumer.commitSync();
```

Commit 요청에 대한 응답을 기다린다.

### commitAsync

```java
consumer.commitAsync((offsets, exception) -> {
    if (exception != null) {
        log.error("Offset commit failed", exception);
    }
});
```

Commit 응답을 기다리지 않고 다음 작업을 수행한다.

실패한 과거 Offset을 무조건 재시도하면
더 최신 Offset을 덮어쓸 수 있으므로 주의해야 한다.

## 6. Offset Commit 시점과 데이터 안정성

### 처리 이전 Commit

```mermaid
flowchart LR
    A[Poll] --> B[Commit]
    B --> C[장애 발생]
    C --> D[메시지 처리 누락]

    style C fill:#ef4444,color:#fff
```

Commit 이후 메시지 처리 전에 장애가 발생하면
해당 메시지가 누락될 수 있다.

At Most Once 방식에 해당한다.

### 처리 이후 Commit

```mermaid
flowchart LR
    A[Poll] --> B[Message Processing]
    B --> C[장애 발생]
    C --> D[Commit 실패 또는 미수행]
    D --> E[메시지 재처리]

    style C fill:#ef4444,color:#fff
```

메시지 처리 이후 Commit 이전에 장애가 발생하면
동일 메시지가 다시 처리될 수 있다.

At Least Once 방식에 해당한다.

| 방식 | 데이터 누락 가능성 | 중복 가능성 |
|---|---|---|
| At Most Once | O | X |
| At Least Once | X | O |
| Exactly Once | X | X |

Exactly Once는 지원되는 처리 범위와
정상적인 장애 복구 조건을 전제로 한다.

## 7. 운영 시 주의사항

- 메시지 처리 완료 이후 Offset Commit 권장
- 메시지 단위보다 배치 단위 Commit으로 오버헤드 감소
- 비동기 처리 시 완료되지 않은 Offset을 커밋하지 않도록 주의

## 8. 핵심 정리

- **Offset**: Partition 내 메시지의 위치
- **Commit**: Consumer Group의 다음 소비 위치 저장

Kafka의 Offset Commit은 소비 진행 위치를 관리하는
기능이지, 개별 메시지의 처리 성공 여부를 관리하는
기능은 아니다.

## 관련 문서

- [Kafka Consumer 메시지 재처리 (Replay)](consumer-replay.md)
- [Kafka Consumer Configuration](consumer-configuration.md)
- [Kafka Consumer Rebalancing](consumer-rebalancing.md)
- [__consumer_offsets 토픽](consumer-offsets-topic.md)
