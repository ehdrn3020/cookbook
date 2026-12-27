# Kafka Consumer Configuration

> 작성일: 2026-12-27

Consumer의 조회 성능·처리량·지연시간, Offset 관리를 좌우하는 핵심 설정만 정리한다.

## 1. 데이터 조회 구조

<img src="images/consumer-fetch-architecture.png" alt="Kafka Consumer 데이터 조회 구조 (Fetch / poll / Offset Commit)" width="760" />

- **Fetch**: Broker → Consumer 내부 버퍼로 데이터를 가져오는 과정
- **Poll**: 버퍼 → 애플리케이션으로 레코드를 반환하는 과정
- **Commit**: Consumer Group의 소비 위치를 저장하는 과정

Fetch와 Poll은 별개다. `poll()`마다 새 Fetch가 발생하지는 않는다.

## 2. Fetch & Poll 설정

Kafka 3.7 기준 기본값.

| 설정 | 기본값 | 설명 |
|---|---|---|
| fetch.min.bytes | 1 Byte | Fetch 응답 최소 데이터 크기 (↑ 처리량 / ↓ 지연) |
| fetch.max.wait.ms | 500ms | 최소 크기 미충족 시 최대 대기 |
| fetch.max.bytes | 50 MiB | Fetch 요청당 최대 응답 크기 |
| max.partition.fetch.bytes | 1 MiB | 파티션별 최대 Fetch 크기 |
| max.poll.records | 500 | `poll()` 당 최대 반환 레코드 수 |

- `fetch.min.bytes` + `fetch.max.wait.ms`: "min 크기 충족 **또는** max 시간 경과" 중 먼저 오는 쪽에 응답.
- `fetch.max.bytes` / `max.partition.fetch.bytes`는 **절대 제한이 아니다.** 첫 배치가
  제한보다 커도 Consumer 진행 보장을 위해 반환될 수 있다.
- `max.poll.records`는 **Broker에서 가져오는 양이 아니라 애플리케이션에 반환하는 레코드 수**다.
  버퍼에 2,000건 있어도 500씩 4번 `poll()`로 나눠 반환된다.

## 3. Offset 관리 설정

| 설정 | 기본값 | 설명 |
|---|---|---|
| auto.offset.reset | latest | 유효한 커밋 Offset이 없을 때 시작 위치 |
| enable.auto.commit | true | Offset 자동 커밋 여부 |
| auto.commit.interval.ms | 5000ms | 자동 커밋 주기 |

`auto.offset.reset` 옵션:

| 옵션 | 설명 |
|---|---|
| earliest | 가장 오래된 유효 Offset부터 |
| latest | 최신 위치부터 |
| none | 유효 커밋 Offset 없으면 예외 |

- **기존 커밋 Offset이 있으면 그 위치부터** 소비한다. `earliest`여도 커밋이 있으면 처음부터 다시 읽지 않는다.
- `enable.auto.commit=true`는 **실제 처리 완료 여부와 무관하게** 주기적으로 커밋한다 →
  중복/누락 위험. 정확성이 중요하면 `false` + `commitSync()`/`commitAsync()` 수동 커밋.

## 4. 설정 예제

### Low Latency

```java
props.put("fetch.min.bytes", 1);
props.put("fetch.max.wait.ms", 100);
props.put("max.poll.records", 100);
```

### High Throughput

```java
props.put("fetch.min.bytes", 1048576);      // 1 MiB
props.put("fetch.max.wait.ms", 500);
props.put("fetch.max.bytes", 52428800);     // 50 MiB
props.put("max.partition.fetch.bytes", 4194304); // 4 MiB
props.put("max.poll.records", 1000);
```

### Offset 수동 관리

```java
props.put("auto.offset.reset", "earliest");
props.put("enable.auto.commit", false);
```

## 5. 운영 시 주의사항 (핵심)

- Fetch 크기↑ → Consumer 메모리 사용량↑
- `max.poll.records`↑ → poll 1회 처리시간↑. 처리시간이 `max.poll.interval.ms`를
  초과하면 Rebalancing 발생.
- 자동·수동 커밋 모두 중복 처리를 완전히 막지는 못한다 (멱등 처리 설계 필요).

## 6. 핵심 정리

- **Fetch**: Broker에서 얼마나 가져올까 (`fetch.*`, `max.partition.fetch.bytes`)
- **Poll**: 애플리케이션이 한 번에 얼마나 처리할까 (`max.poll.records`)
- **Commit**: 어디까지 소비했는지 언제 기록할까 (`enable.auto.commit`, 수동 커밋)

세 축을 구분해 Latency / Throughput / 데이터 안정성을 조정한다.

## 관련 문서

- [Kafka Consumer Rebalancing](consumer-rebalancing.md)
- [__consumer_offsets 토픽](consumer-offsets-topic.md)
- [Kafka Producer 전송 최적화](producer-send-optimization.md)
