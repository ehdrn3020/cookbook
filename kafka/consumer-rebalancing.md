# Kafka Consumer Rebalancing

> 작성일: 2026-12-27

## 1. 개요

Rebalancing은 Consumer Group 내에서 Consumer에게
할당된 파티션을 재조정하는 과정이다.

## 2. Rebalancing 발생 조건

- Consumer Group에 새로운 Consumer 추가
- Consumer 종료 또는 장애 발생
- session.timeout.ms 초과
- max.poll.interval.ms 초과
- Topic 파티션 증가
- Consumer의 구독 Topic 변경

## 3. Rebalancing 종류

### Eager Rebalancing

모든 Consumer가 기존 파티션을 반환한 후 재할당한다.
리밸런싱 과정에서 전체 메시지 소비가 일시적으로 중단된다.

> Eager(및 Classic 프로토콜 전체)는 Kafka 4.x에서 아직 지원되지만 퇴출 수순에 들어갔다. 
> KIP-1274에서 향후 Classic 프로토콜을 KafkaConsumer에서 제거하는
> 방향을 제안 중이며, New Consumer Protocol에는 Eager(전체 반환) 방식 자체가 없다. (릴리스·일정은 미확정)

<img src="images/eager-rebalancing.png" alt="Eager Rebalancing 흐름" width="760" />

### Cooperative Rebalancing

이동이 필요한 파티션만 반환하고 재할당한다.
나머지 파티션은 계속 소비할 수 있다.

<img src="images/cooperative-rebalancing.png" alt="Cooperative Rebalancing 흐름" width="760" />

Classic Protocol에서 Cooperative 설정:

```java
props.put("partition.assignment.strategy",
    CooperativeStickyAssignor.class.getName());
```

### 리벨런싱 예제
<img src="images/rebalance-partition-reassignment.png" alt="Consumer 3 추가 시 Eager vs Cooperative 파티션 재배치" width="860" />

P2, P5만 기존 Consumer에서 반환한 후
Consumer 3에 할당한다.

나머지 파티션은 메시지 소비를 계속한다.
각 Consumer의 할당 조정은 독립적으로 진행된다.


## 4. Group Coordinator

Consumer Group을 관리하는 Broker 측 컴포넌트이다.

주요 역할:

- Consumer Group 멤버 관리
- Heartbeat 및 Consumer 장애 감지
- Rebalancing 조율
- Offset Commit 및 조회 관리

Classic Protocol에서는 Group Coordinator가
리밸런싱을 조율하고 Consumer Group Leader가
파티션 할당 계획을 계산한다.

## 5. KIP-848: New Consumer Group Protocol

Kafka 4.0부터 정식 지원하는 Consumer Group Protocol이다.

기존 Consumer 중심의 파티션 할당 방식에서
Broker 중심의 점진적 리밸런싱 방식으로 변경되었다.

특정 Consumer(Leader)에 대한 의존을 제거해 더 빠르고 안정적인 리밸런싱을 제공한다.

<img src="images/group-coordinator-architecture.png" alt="Classic Protocol 기준 Group Coordinator와 Consumer 구조" width="680" />

위 그림은 Classic Protocol 기준이다. (Consumer A가 Group Leader)

<img src="images/consumer-rebalance-protocol.png" alt="Classic Protocol vs New Consumer Protocol 흐름 비교" width="820" />

- **Classic Protocol**: Group Coordinator가 멤버 정보를 Consumer Leader에게
  전달 → Leader가 파티션 할당 계획을 계산해 제출 → Coordinator가 할당 결과를
  각 Consumer에게 배포.
- **New Consumer Protocol**: Group Coordinator(Broker)가 파티션 할당을 직접
  계산하고, Heartbeat로 각 Consumer와 조정. Leader가 없다.

New Consumer Protocol의 특징:

- Consumer Group Leader 불필요
- Broker에서 파티션 할당 직접 계산
- Heartbeat 기반 파티션 할당 조정
- 전체 Consumer의 동기화 대기 불필요
- Consumer별 독립적인 점진적 리밸런싱


## 6. 설정 방법

Kafka 4.0 이상 기준:

```java
props.put("group.protocol", "consumer");
props.put("group.remote.assignor", "uniform");
```

| 설정 | 설명 |
|---|---|
| group.protocol | Consumer Group 프로토콜 |
| group.remote.assignor | Broker 측 파티션 할당 전략 |

New Consumer Protocol에서는
CooperativeStickyAssignor를 별도로 설정하지 않는다.

## 7. Rebalancing 방식 비교

| 구분 | Eager | Cooperative | KIP-848 |
|---|---|---|---|
| 프로토콜 | Classic | Classic | Consumer |
| 할당 계산 | Consumer Leader | Consumer Leader | Broker |
| 파티션 전체 반환 | O | X | X |
| 그룹 전체 동기화 | 필요 | 필요 | 불필요 |
| 점진적 재할당 | X | O | O |
| Consumer Leader | 필요 | 필요 | 불필요 |


## 관련 문서

- [__consumer_offsets 토픽](consumer-offsets-topic.md)
- [파티션 증설없이 병렬처리](parallel-processing-without-partition-increase.md)
