# Kafka Producer 전송 최적화

> 작성일: 2026-12-26

## 1. 개요

Producer의 메시지 전송 지연시간(Latency)을 줄이고
처리량(Throughput)을 최적화하기 위한 설정을 정리한다.

## 2. 주요 설정

| 설정 | 설명 | 기본값 (Kafka 3.7) |
|---|---|---|
| linger.ms | 배치 전송 대기시간 | 0ms |
| batch.size | 파티션별 배치 크기 | 16KB |
| acks | Broker 응답 조건 | all |
| compression.type | 메시지 압축 방식 | none |
| max.block.ms | 버퍼 확보 및 메타데이터 조회 최대 대기시간 | 60000ms |

## 3. 메시지 전송 구조

설정이 전송 파이프라인의 어느 지점에 작용하는지 (acks 제외):

<img src="images/producer-send-optimization.png" alt="Kafka Producer 전송 최적화 설정 관계" width="700" />

- linger.ms: 배치 전송 대기시간 제어
- batch.size: 파티션별 배치 크기 제어
- compression.type: 배치 데이터 압축
- acks: 메시지 전송 완료 조건 제어

## 4. 저지연 설정 예제

```java
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.Producer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.serialization.StringSerializer;

import java.util.Properties;

public class LowLatencyProducer {

    public static void main(String[] args) {
        Properties props = new Properties();

        // 연결 및 직렬화
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        // 저지연 최적화 설정
        props.put(ProducerConfig.LINGER_MS_CONFIG, 0);          // 배치 대기 없이 즉시 전송
        props.put(ProducerConfig.BATCH_SIZE_CONFIG, 16384);     // 16KB
        props.put(ProducerConfig.ACKS_CONFIG, "all");           // 데이터 안정성 유지
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4"); // 네트워크 비용 절감

        try (Producer<String, String> producer = new KafkaProducer<>(props)) {
            ProducerRecord<String, String> record =
                    new ProducerRecord<>("example-topic", "key-1", "message-value");

            // 비동기 전송 + 콜백으로 결과 확인
            producer.send(record, (metadata, exception) -> {
                if (exception != null) {
                    exception.printStackTrace();
                } else {
                    System.out.printf("sent to %s-%d @ offset %d%n",
                            metadata.topic(), metadata.partition(), metadata.offset());
                }
            });

            producer.flush(); // 버퍼에 남은 배치 강제 전송
        }
    }
}
```

데이터 안정성을 유지하면서 전송 지연시간을 줄이는
설정 예시이다. (`try-with-resources`로 `producer.close()`가 자동 호출되어
남은 배치가 flush된 뒤 종료된다.)

## 5. 동기 전송과 비동기 전송

### 비동기 전송

```java
producer.send(record);
```

Broker 응답을 기다리지 않고 다음 작업을 수행한다.

### 동기 전송

```java
producer.send(record).get();
```

Broker 응답이 완료될 때까지 호출 스레드가 대기한다.

## 6. 버전별 변경 사항

- Kafka 3.0: acks 기본값 1 → all
- Kafka 4.0: linger.ms 기본값 0ms → 5ms

## 7. 핵심 정리

데이터 안정성을 위해 acks=all을 유지하고,
linger.ms, batch.size, compression.type을 조정한다.

Latency와 Throughput은 트레이드오프 관계이므로
실제 트래픽을 기반으로 성능을 검증해야 한다.
