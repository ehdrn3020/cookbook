# Kafka Consumer 메시지 재처리 (Replay)

> 작성일: 2026-12-31

## 1. 개요

Replay는 이미 소비한 메시지를 특정 Offset 또는 시간 기준으로
다시 읽어 처리하는 작업이다.

Kafka는 메시지를 소비해도 삭제하지 않으므로,
Retention 기간 안에 있는 메시지는 다시 읽을 수 있다.

Commit Offset은 "다음에 읽을 위치"만 나타내며
개별 메시지의 처리 성공 여부는 기록하지 않는다.
따라서 재처리 범위와 중복 방지는 직접 설계해야 한다.

## 2. 재처리가 필요한 상황

- 현재 Commit Offset: 5000
- 처리 실패 구간: 4550 ~ 4600
- 정상 처리 구간: 나머지 Offset

이미 Commit Offset이 5000까지 진행되었으므로
Consumer를 재시작해도 실패 구간은 다시 읽지 않는다.

## 3. 재처리 방식 선택

| 방식 | 적합한 상황 | 기존 Group 영향 | 종료 지점 |
|---|---|---|---|
| 별도 Consumer + seek() | 실패한 Offset을 정확히 아는 경우 | 없음 | 직접 지정 |
| 별도 Consumer + offsetsForTimes() | 장애 시간대만 아는 경우 | 없음 | 직접 지정 |
| Offset Reset (CLI) | 특정 시점 이후를 전부 다시 처리하는 경우 | 있음 (중단 필요) | 없음 (최신까지 재소비) |

일부 구간만 복구할 때는 별도 Consumer를 사용한다.
실시간 소비를 멈추지 않고 필요한 구간만 처리할 수 있다.

## 4. 재처리 범위 정하기

범위는 `시작 Offset 이상, 종료 Offset 미만`으로 정의한다.
4550 ~ 4600을 재처리하면 start = 4550, end = 4601이다.

### Offset을 아는 경우

```java
TopicPartition tp = new TopicPartition("live-topic", 0);

Map<TopicPartition, Long> start = Map.of(tp, 4550L);
Map<TopicPartition, Long> end = Map.of(tp, 4601L);
```

### 시간대만 아는 경우

offsetsForTimes()는 Partition별로 해당 시각 이상의
첫 번째 메시지 Offset을 반환한다.
Offset은 Partition마다 다르므로 전체 Partition을 각각 조회한다.

```java
static Map<TopicPartition, Long> offsetsAt(
        Consumer<?, ?> consumer, String topic, Instant time) {

    List<TopicPartition> partitions = consumer.partitionsFor(topic).stream()
        .map(p -> new TopicPartition(p.topic(), p.partition()))
        .toList();

    Map<TopicPartition, Long> query = new HashMap<>();
    partitions.forEach(tp -> query.put(tp, time.toEpochMilli()));

    // 해당 시각 이후 메시지가 없으면 null이므로 현재 끝 Offset을 사용
    Map<TopicPartition, Long> result = new HashMap<>(consumer.endOffsets(partitions));
    consumer.offsetsForTimes(query).forEach((tp, found) -> {
        if (found != null) {
            result.put(tp, found.offset());
        }
    });
    return result;
}
```

```java
Instant from = OffsetDateTime.parse("2026-12-27T14:20:00+09:00").toInstant();
Instant to = OffsetDateTime.parse("2026-12-27T14:40:00+09:00").toInstant();

Map<TopicPartition, Long> start = offsetsAt(consumer, "live-topic", from);
Map<TopicPartition, Long> end = offsetsAt(consumer, "live-topic", to);
```

Record Timestamp는 실제 Event Time과 다를 수 있고
Offset 순서와 일치하지 않을 수도 있다.
경계에서 누락되지 않도록 시작과 종료에 여유를 둔다.

## 5. 재처리 Consumer 구현

```java
props.put("group.id", "live-topic-replay");  // 기존 Group과 분리
props.put("enable.auto.commit", false);
props.put("auto.offset.reset", "none");      // 삭제된 Offset이면 예외 발생
```

```java
static void replay(
        Consumer<String, String> consumer,
        Map<TopicPartition, Long> start,
        Map<TopicPartition, Long> end,
        java.util.function.Consumer<ConsumerRecord<String, String>> process) {

    Set<TopicPartition> remaining = new HashSet<>();
    start.forEach((tp, offset) -> {
        if (offset < end.get(tp)) {
            remaining.add(tp);
        }
    });

    consumer.assign(remaining);
    remaining.forEach(tp -> consumer.seek(tp, start.get(tp)));

    while (!remaining.isEmpty()) {
        for (ConsumerRecord<String, String> record : consumer.poll(Duration.ofSeconds(1))) {
            TopicPartition tp = new TopicPartition(record.topic(), record.partition());
            if (record.offset() < end.get(tp)) {
                process.accept(record);
            }
        }

        // 종료 Offset에 도달한 Partition은 더 이상 읽지 않음
        for (TopicPartition tp : List.copyOf(remaining)) {
            if (consumer.position(tp) >= end.get(tp)) {
                consumer.pause(List.of(tp));
                remaining.remove(tp);
            }
        }
    }
}
```

- assign(): Partition을 직접 지정한다. Group 리밸런싱에 참여하지 않는다.
- seek(): 소비 시작 Offset을 지정한다.
- position(): 다음에 읽을 Offset이다. 종료 여부를 판단하는 기준이다.

종료 조건을 `record.offset() == 4600`으로 비교하면 안 된다.
Compaction이나 트랜잭션으로 해당 Offset이 비어 있으면
종료하지 못할 수 있다.

종료 Offset은 현재 끝 Offset(endOffsets) 이하여야 한다.
더 크게 지정하면 새 메시지가 들어올 때까지 종료되지 않는다.

이 예제는 진행 위치를 저장하지 않는다.
중간에 실패하면 시작 Offset부터 다시 처리한다.

## 6. 기존 Group의 Offset Reset

특정 시점 이후를 전부 다시 처리할 때 사용한다.
해당 Group의 Consumer를 모두 종료한 뒤 실행한다.

```bash
# 1. 변경 결과 미리 확인
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --topic live-topic \
  --reset-offsets --to-datetime 2026-12-27T14:20:00.000+09:00 \
  --dry-run

# 2. 확인 후 --dry-run을 --execute로 바꿔 적용
```

| 옵션 | 이동 위치 |
|---|---|
| --to-datetime | 지정한 시각 |
| --to-offset | 지정한 Offset |
| --shift-by -100 | 현재 Commit Offset에서 100개 이전 |
| --to-earliest | 남아 있는 가장 오래된 메시지 |

특정 Partition만 변경하려면 `--topic live-topic:0`으로 지정한다.

시각에는 `+09:00`처럼 시간대를 명시한다.
실행 전 현재 Commit Offset을 기록해 두면 원래 위치로 되돌릴 수 있다.

## 7. 중복 처리 방지

시간 기준으로 범위를 잡으면 정상 처리된 메시지가 포함될 수 있다.

```mermaid
flowchart LR
    A["4500 ~ 4549<br/>정상 처리 완료"]
    B["4550 ~ 4600<br/>처리 실패"]
    C["4601 ~ 4999<br/>정상 처리 완료"]

    A --> B --> C

    style A fill:#f59e0b,color:#000
    style B fill:#ef4444,color:#fff
```

4500부터 4600까지 재처리하면 4500 ~ 4549가 중복 처리된다.
Kafka는 이미 처리된 메시지를 구분하지 못하므로
처리 로직에서 중복을 막아야 한다.

| 방법 | 내용 |
|---|---|
| Upsert | 고유 키 기준으로 덮어써 여러 번 처리해도 결과가 같게 한다 |
| 처리 이력 확인 | 처리한 메시지 ID를 저장하고 이미 있으면 건너뛴다 |
| 외부 호출 차단 | 알림·결제처럼 되돌릴 수 없는 동작은 재처리 시 제외한다 |

Upsert는 오래된 메시지가 최신 값을 덮어쓸 수 있다.
버전이나 수정 시각을 비교해 더 최신일 때만 반영한다.

## 8. 재처리 절차

1. 실패 원인을 먼저 수정한다. 그대로 재처리하면 같은 실패가 반복된다.
2. 실패 구간의 메시지가 Retention 기간 안에 있는지 확인한다.
3. Partition별 시작·종료 Offset을 정한다.
4. 중복 방지 방법을 확인한다.
5. 일부 구간으로 먼저 검증한 뒤 전체를 실행한다.
6. 처리 건수와 결과 데이터를 확인한다.

대량 재처리는 Broker와 DB에 부하를 줄 수 있으므로
처리 속도를 제한하고 기존 Consumer의 Lag을 함께 확인한다.

## 9. 핵심 정리

- 일부 구간 복구는 별도 group.id의 Consumer로 처리한다.
- 시간만 알면 offsetsForTimes()로 Partition별 Offset을 구한다.
- 종료 여부는 메시지 Offset이 아니라 position()으로 판단한다.
- 재처리는 중복을 전제로 하고 처리 로직을 멱등하게 만든다.

## 관련 문서

- [Kafka Consumer Offset & Commit](consumer-offset-commit.md)
- [Kafka Consumer Configuration](consumer-configuration.md)
- [__consumer_offsets 토픽](consumer-offsets-topic.md)
