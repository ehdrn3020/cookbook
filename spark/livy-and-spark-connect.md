# Livy와 Spark Connect 비교

> 작성일: 2026-12-18

- 둘 다 "Spark 드라이버를 원격에서 호출"하는 방법이지만, 프로토콜·세대·지원 범위가 다르다
- Spark Connect는 Spark 3.4+에서만 가능하다.

## 목차

- [한눈에 보기](#한눈에-보기)
- [각각 무엇인가](#각각-무엇인가)
- [아키텍처 차이](#아키텍처-차이)
- [무엇이 가능한가](#무엇이-가능한가)
- [한계](#한계)
- [언제 무엇을 쓰나](#언제-무엇을-쓰나)
- [관련 문서](#관련-문서)

## 한눈에 보기

| | Livy | Spark Connect |
| --- | --- | --- |
| 정체 | 별도 Apache 프로젝트 (Spark 외부) | Spark 내장 기능 (Spark 3.4+) |
| 프로토콜 | REST (HTTP/JSON) | gRPC + Protobuf |
| 클라이언트가 보내는 것 | 코드 조각(문자열) 또는 잡 jar | 미해석 논리 계획(unresolved logical plan) |
| 드라이버 위치 | Livy 서버가 띄우는 원격 Spark | 서버 쪽 Spark Connect 서버 |
| 세션 공유 | 여러 클라이언트가 한 세션 공유 가능 | 클라이언트마다 세션 (서버가 다중 세션 관리) |
| 클라이언트-서버 버전 결합 | 느슨 (REST라 독립적) | 느슨 (얇은 클라이언트, 버전 분리가 설계 목표) |
| 주 사용 언어 | Scala/Python/R/SQL (세션 종류로) | PySpark/Scala, 서드파티(Go·Rust 등) |
| 성숙도 | 오래됨, 안정적 | 3.4 도입, 3.5에서 확장 |

## 각각 무엇인가

### Livy — REST로 Spark 세션/잡 제출

- Apache Livy는 Spark와 **별개 프로젝트**다. Spark 클러스터 앞에 REST 서버로 선다.
- 클라이언트는 HTTP로 세션을 만들고, 그 세션에 코드(문자열)나 잡을 던진다. Livy가 대신 `spark-submit` 하고 결과를 JSON으로 돌려준다.
- 두 가지 모드:
  - **Interactive(session)**: REPL처럼 한 세션에 statement를 계속 보낸다. 노트북(Zeppelin 등) 뒤에서 많이 쓰였다.
  - **Batch**: jar/py 파일을 제출하는 1회성 잡.

```
# 세션 생성
POST /sessions          { "kind": "spark" }
# 코드 실행
POST /sessions/0/statements   { "code": "spark.range(10).count()" }
# 결과 조회
GET  /sessions/0/statements/0
```

### Spark Connect — gRPC로 원격 Spark 연결 (3.4+)

- Spark 3.4부터 들어온 **Spark 내장** 기능이다.
- 클라이언트(얇은 라이브러리)가 DataFrame API를 호출하면, 그 호출이 **미해석 논리 계획**으로 직렬화돼 gRPC로 서버에 전달된다. 서버가 분석·최적화·실행하고 결과를 Arrow로 돌려준다.
- 목표는 **클라이언트와 드라이버의 분리**다. 클라이언트에는 Spark 전체(JVM 드라이버)가 필요 없다.

```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.remote("sc://host:15002").getOrCreate()
spark.range(10).count()
```

## 아키텍처 차이

<img src="images/livy-and-spark-connect.png" alt="Livy와 Spark Connect 아키텍처" width="600" />

```
[Livy]
클라이언트 ──REST──▶ Livy 서버 ──spark-submit──▶ Spark 드라이버 ──▶ Executor
           (코드/잡 문자열)        (세션마다 드라이버)

[Spark Connect]
클라이언트 ──gRPC──▶ Spark Connect 서버 ──▶ (서버 안 드라이버) ──▶ Executor
   (논리 계획)          (세션별 플랜 실행)
```

- **Livy**: 클라이언트가 "무엇을 실행하라"는 코드를 통째로 보낸다. 드라이버는 Livy가 원격에 띄운다.
- **Spark Connect**: 클라이언트가 DataFrame 연산을 짜면, 그게 **계획(plan)**으로 바뀌어 전송된다. 클라이언트 쪽에는 Spark 엔진이 없다.
- 그래서 Spark Connect 클라이언트는 가볍고(의존성 적음) 애플리케이션에 바로 임베드하기 좋다. Livy는 그 앞에 REST 게이트웨이가 하나 더 있는 구조다.

## 무엇이 가능한가

| 할 수 있는 일 | Livy | Spark Connect |
| --- | --- | --- |
| 원격에서 Spark 실행 | O | O |
| 여러 클라이언트가 **한 세션** 공유 | O | △ (세션은 분리, 서버가 다중 관리) |
| 세션 없이 **잡 제출(batch)** | O | X (연결형, 잡 제출 모델 아님) |
| 결과를 애플리케이션으로 반환 | O (JSON) | O (Arrow, DataFrame 그대로) |
| 노트북/REST 통합 | O (REST라 쉬움) | △ (gRPC 클라이언트 필요) |
| 클라이언트에 Spark 미설치로 사용 | △ (HTTP만 있으면 되나 결과 가공은 직접) | O (얇은 클라이언트가 DataFrame API 제공) |
| 서드파티 언어(Go·Rust 등) | △ (REST 직접 호출) | O (gRPC 클라이언트 제공·확장) |

## 한계

**Livy**

- Spark와 버전이 맞아야 한다. 신규 Spark 버전 지원이 프로젝트 업데이트에 달려 있다.
- 코드를 문자열로 보내는 interactive 모드는 타입 안정성이 없고, IDE 지원을 못 받는다.
- REST + 세션 상태 관리라, 결과가 커지면 직렬화/전송 부담이 있다.

**Spark Connect**

- **Spark 3.4 미만에서는 아예 못 쓴다.** 사내 배치가 3.2라면 대상이 아니다.
- **RDD API, SparkContext 직접 접근은 지원 안 함** — DataFrame/SQL 중심이다.
- 드라이버 내부 객체에 직접 붙는 코드(일부 UDF 패턴, `sparkContext.*`)는 제약이 있다. Python UDF 등은 지원되지만, 드라이버 JVM 객체에 의존하는 코드는 안 된다 (추정 — 버전별로 지원 범위가 달라 확인 필요).
- 아직 Livy만큼 "앞단 REST 게이트웨이" 생태계(권한·멀티테넌시 도구)가 두텁지는 않다 (추정).

## 언제 무엇을 쓰나

| 상황 | 선택 |
| --- | --- |
| Spark 3.2 등 3.4 미만 | **Livy** (Spark Connect 불가) |
| REST로 잡 제출/노트백엔드가 필요 | **Livy** |
| 애플리케이션(예: 웹서버·Go 서비스)에서 DataFrame을 직접 다루고 싶음 | **Spark Connect** |
| 클라이언트에 Spark 전체를 깔기 싫음 | **Spark Connect** |
| 여러 사용자가 한 세션/리소스를 공유 | **Livy** (세션 공유 모델) |
| 최신 Spark(3.4+)에서 드라이버-클라이언트 분리가 목표 | **Spark Connect** |

요약:

- **버전이 먼저 가른다.** 3.4 미만이면 Livy뿐이다.
- 3.4+라면, "REST·잡 제출·세션 공유"는 Livy, "얇은 클라이언트로 DataFrame을 앱에 임베드"는 Spark Connect가 맞다.

## 확인한 것 / 추정한 것

- «확인» Spark Connect는 Spark 3.4 도입, gRPC+Protobuf 기반, DataFrame 중심이라는 점. Livy는 별도 Apache 프로젝트로 REST 기반 세션/배치 제출이라는 점.
- «추정» 세부 지원 범위(특정 UDF/RDD 제약, 서드파티 클라이언트 목록, 생태계 성숙도)는 버전마다 달라 원문 대조가 필요하다.
- «확인 안 함» 사내에서 실제로 쓰는 Spark 버전과 Livy 설치 여부. `spark-submit --version` 또는 클러스터 설정으로 확인.

## 관련 문서

- [Spark 안의 Hive — 실행과 메타데이터 클라이언트](hive-in-spark-execution-and-metastore-client.md)
- [architecture.md](architecture.md)
- [Yarn 실행 프로세스](../hadoop/yarn-execution-process.md)
