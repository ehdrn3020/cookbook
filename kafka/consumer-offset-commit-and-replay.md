# Kafka Consumer Offset & Commit / Replay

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

## 7. Kafka 메시지 재처리 (Replay)

### 장애 발생 예시

- 현재 Commit Offset: 5000
- 처리 실패 구간: 4550 ~ 4600
- 정상 처리 구간: 나머지 Offset

이미 Commit Offset이 5000까지 진행되었으므로
일반적인 Consumer 재시작으로는 실패 구간을 복구할 수 없다.

### seek()를 이용한 재처리

별도의 Replay Consumer를 생성하여
특정 Partition과 Offset부터 소비한다.

```java
props.put("enable.auto.commit", false);

TopicPartition tp = new TopicPartition("live-topic", 0);

consumer.assign(List.of(tp));
consumer.seek(tp, 4550L);

boolean running = true;

while (running) {
    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(1000));

    for (ConsumerRecord<String, String> record : records) {
        if (record.offset() > 4600L) {
            running = false;
            break;
        }

        process(record);

        if (record.offset() == 4600L) {
            running = false;
            break;
        }
    }
}
```

- assign(): 소비할 Partition 직접 지정
- seek(): 소비 시작 Offset 지정
- 기존 Consumer Group의 Commit Offset에 영향을 주지 않음
- 별도 group.id 사용 권장

실제 운영에서는 Offset 공백, 빈 Poll,
Retention 및 종료 조건을 추가로 고려해야 한다.

## 8. 시간 기준 Offset 조회

offsetsForTimes()를 이용하면 특정 Timestamp 이상의
첫 번째 메시지 Offset을 조회할 수 있다.

```java
TopicPartition tp = new TopicPartition("live-topic", 0);

long timestamp = Instant.parse(
    "2026-12-27T14:20:00+09:00"
).toEpochMilli();

Map<TopicPartition, OffsetAndTimestamp> offsets =
    consumer.offsetsForTimes(Map.of(tp, timestamp));

OffsetAndTimestamp result = offsets.get(tp);

if (result != null) {
    consumer.assign(List.of(tp));
    consumer.seek(tp, result.offset());
}
```

특정 시간대의 데이터를 재처리할 때 활용할 수 있다.

시작 시간과 종료 시간을 각각 Offset으로 변환하면
Partition별 재처리 범위를 설정할 수 있다.

단, Kafka Record Timestamp와 실제 Event Time은
서로 다를 수 있으므로 주의해야 한다.

## 9. 재처리 시 중복 발생 문제

예를 들어 다음과 같은 상황이다.

- 실제 처리 실패 시작 Offset: 4550
- 시간 기준으로 조회된 시작 Offset: 4500

```mermaid
flowchart LR
    A["4500 ~ 4549<br/>정상 처리 완료"]
    B["4550 ~ 4600<br/>처리 실패"]
    C["4601 ~ 4999<br/>정상 처리 완료"]

    A --> B --> C

    style A fill:#f59e0b,color:#000
    style B fill:#ef4444,color:#fff
```

4500부터 4600까지 재처리하면
4500 ~ 4549 구간의 데이터가 중복 처리될 수 있다.

Kafka는 Partition별 Commit Offset을 관리하지만
개별 메시지의 처리 성공 여부는 관리하지 않는다.

따라서 Kafka 자체만으로 이미 처리된 메시지를
구분하여 재처리 대상에서 제외할 수 없다.

## 10. 재처리 방식 비교

| 방식 | 사용 목적 | 특징 |
|---|---|---|
| seek() | 특정 Offset 재처리 | 별도 Consumer 사용 가능 |
| offsetsForTimes() | 시간 기준 재처리 | Timestamp를 Offset으로 변환 |
| Offset Reset | 기존 Group 재처리 | 이후 데이터 전체 재소비 |

## 11. 운영 시 주의사항

- 메시지 처리 완료 이후 Offset Commit 권장
- 메시지 단위보다 배치 단위 Commit으로 오버헤드 감소
- 재처리 시 기존 Consumer Group과 분리 권장
- Partition별 시작 및 종료 Offset 관리
- Kafka Retention 기간 확인
- 비동기 처리 시 완료되지 않은 Offset을 커밋하지 않도록 주의
- 재처리 파이프라인의 중복 방지 전략 사전 수립

## 12. 핵심 정리

- **Offset**: Partition 내 메시지의 위치
- **Commit**: Consumer Group의 다음 소비 위치 저장
- **Replay**: 특정 Offset 또는 시간 기준 메시지 재소비

Kafka의 Offset Commit은 소비 진행 위치를 관리하는
기능이지, 개별 메시지의 처리 성공 여부를 관리하는
기능은 아니다.

## 관련 문서

- [Kafka Consumer Configuration](consumer-configuration.md)
- [Kafka Consumer Rebalancing](consumer-rebalancing.md)
- [__consumer_offsets 토픽](consumer-offsets-topic.md)
