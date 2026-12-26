# Kafka Producer Quota & Throttling

> 작성일: 2026-12-26

## 1. 개요

- Quota: Broker에서 클라이언트의 데이터 전송량을 제한하는 기능
- Throttling: Quota 초과 시 요청을 지연시켜 전송 속도를 제한하는 동작

특정 Producer의 리소스 독점 및 Broker 과부하를
방지하기 위해 사용한다.

## 2. 언제 사용하나

Quota/Throttling은 전송 속도를 올리는 튜닝이 아니라, 특정 클라이언트를
느리게 만들어 전체 클러스터를 지키는 **보호 장치**다. 성능 최적화
(`linger.ms`/`batch.size` 등)와는 목적이 반대다.

| 상황 | 설명 |
|---|---|
| 공용 클러스터(멀티테넌트) | 여러 팀·서비스가 한 Kafka를 공유 → 한 Producer가 대량 전송으로 다른 팀 지연 유발하는 것을 방지 |
| 배치/백필 작업 격리 | 대량 적재 배치(재처리·마이그레이션)가 실시간 파이프라인 대역폭을 잠식하지 않도록 제한 |
| 불안정·버그 클라이언트 방어 | 루프 버그·재시도 폭주로 트래픽이 튀는 클라이언트를 브로커 차원에서 상한 설정 |
| 브로커 과부하 예방 | 디스크 I/O·네트워크·요청 스레드(`request_percentage`) 포화로 인한 클러스터 불안정 방지 |
| SLA·등급제 | 테넌트별 보장 대역폭을 다르게 둘 때 (예: 우선 등급 분리) |

**안 써도 되는 경우**

- 단일 팀 전용 클러스터에서 클라이언트 수가 적고 트래픽이 예측 가능하면 불필요하다.
- 상시 초과가 정상 부하라면 Quota로 누르면 안 된다. 쓰로틀링이 버퍼 부족·
  `delivery.timeout.ms` 초과를 유발하므로, 이때는 한도 상향이나 증설이 근본 해결이다.
  Quota는 "가끔 튀는 것"을 막는 용도지 "상시 초과"를 해결하는 도구가 아니다.

## 3. 동작 구조

<img src="images/producer-quota-and-throttling.png" alt="Kafka Producer Quota & Throttling 동작 구조" width="700" />

Producer A의 Quota가 10 MiB/s인 경우,
30 MiB/s를 전송하면 Broker가 Throttling을 적용하여
평균 전송량을 제한한다.

## 4. 쓰로틀링이 지속되면 (Producer 역압)

Throttling은 메시지를 버리는 게 아니라 Producer의 전송 속도를 눌러
평균을 맞춘다. 제한이 지속되면 그 영향이 버퍼를 거쳐 애플리케이션까지
역압(backpressure)으로 전달된다.

<img src="images/producer-quota-backpressure.png" alt="Quota 지속 시 Producer 역압 (버퍼 축적 3단계)" width="760" />

| 구간 | `send()` 체감 | 상태 |
|---|---|---|
| 초과 직후 | 안 밀림 | 버퍼(RecordAccumulator)가 흡수 |
| 지속 초과 | 점점 느려짐 | 버퍼가 채워지는 중 |
| 버퍼 포화 | 블로킹(`max.block.ms`) → 실패 | 애플리케이션까지 역압 |

동작 순서:

1. `producer.send()`는 메시지를 버퍼에 넣고 즉시 리턴한다 (비동기). 버퍼에
   자리가 있는 동안은 쓰로틀링 중이어도 애플리케이션이 막히지 않는다.
2. 제한이 지속되면 Broker가 ACK를 늦게 줘 in-flight 요청이 비워지지 않고,
   버퍼로 넣는 속도 > 브로커로 빠지는 속도가 되어 버퍼(`buffer.memory`,
   기본 32MB)가 찬다.
3. 버퍼가 꽉 차면 다음 `send()`가 `max.block.ms`(기본 60초)만큼 블로킹되고,
   그 안에도 자리가 안 나면 예외가 발생한다.

즉 "전송량 10 MiB/s로 눌리는데 애플리케이션이 계속 30 MiB/s로 넣으면,
차이 20 MiB/s가 버퍼에 쌓이다가 결국 터진다." 그래서 **상시 초과가 정상
부하라면 Quota로 누르면 안 되고 한도 상향·증설이 근본 해결**이다
([2. 언제 사용하나](#2-언제-사용하나) 참고).

## 5. 주요 Quota 설정

| 설정 | 설명 |
|---|---|
| producer_byte_rate | 초당 데이터 생산량 제한 |
| consumer_byte_rate | 초당 데이터 소비량 제한 |
| request_percentage | 요청 처리 스레드 사용 시간 비율 제한 |

Quota는 user, client.id 또는 두 항목의 조합을
기준으로 설정할 수 있다.

```bash
# client.id 기준
kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --entity-type clients --entity-name live-producer \
  --add-config producer_byte_rate=10485760

# user(principal) 기준
kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --entity-type users --entity-name app-user \
  --add-config producer_byte_rate=10485760

# user + client.id 조합 기준 (가장 세밀, 우선 적용)
kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --entity-type users --entity-name app-user \
  --entity-type clients --entity-name live-producer \
  --add-config producer_byte_rate=10485760
```

> client.id는 Producer가 보내는 값이라 변경이 쉬우므로, 강제 제한이 필요하면
> user(principal) 기준이나 조합 기준이 더 안전하다.

## 6. 설정 방법

### Quota 설정 (10 MiB/s)

```bash
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter \
  --entity-type clients \
  --entity-name live-producer \
  --add-config producer_byte_rate=10485760
```

### Quota 조회

```bash
kafka-configs.sh --bootstrap-server localhost:9092 \
  --describe \
  --entity-type clients \
  --entity-name live-producer
```

### Quota 삭제

```bash
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter \
  --entity-type clients \
  --entity-name live-producer \
  --delete-config producer_byte_rate
```

## 7. Producer 설정과의 차이

| 설정 | 제어 주체 | 제어 대상 |
|---|---|---|
| linger.ms | Producer | 배치 전송 대기시간 |
| batch.size | Producer | 배치 크기 |
| max.block.ms | Producer | 버퍼 및 메타데이터 확보 대기시간 |
| producer_byte_rate | Broker | 초당 데이터 전송량 |

Producer 설정은 전송 효율을 제어하고,
Quota는 Broker에서 전송량을 강제로 제한한다.

## 8. 주요 모니터링 지표

| Metric | 설명 |
|---|---|
| produce-throttle-time-avg | 평균 Throttling 시간 |
| produce-throttle-time-max | 최대 Throttling 시간 |
| outgoing-byte-rate | 초당 네트워크 전송량 |
| record-send-rate | 초당 메시지 전송 건수 |

## 9. 핵심 정리

- Producer Configuration: 전송 성능 및 효율 최적화
- Quota: Broker 리소스 보호 및 전송량 제한
- Throttling: Quota 초과 시 전송 속도 제한

## 관련 문서

- [Kafka Producer 전송 최적화](producer-send-optimization.md)
