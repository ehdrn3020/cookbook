# JBOD 디스크 고장과 HDFS 재복제

> 작성일: 2026-12-02

- 기본값은 Hadoop 3.x 기준. 클러스터 실제 값은 `hdfs getconf -confKey <설정명>`으로 확인

## 목차

- [JBOD와 볼륨](#jbod와-볼륨)
- [재복제가 시작되는 시점](#재복제가-시작되는-시점)
- [디스크 고장은 누가 언제 감지하나](#디스크-고장은-누가-언제-감지하나)
- [고장 판정 이후 처리](#고장-판정-이후-처리)
- [재복제 진행 속도](#재복제-진행-속도)
- [관련 설정](#관련-설정)
- [확인과 복구](#확인과-복구)
- [관련 문서](#관련-문서)

## JBOD와 볼륨

- DataNode는 RAID 없이 디스크를 각각 마운트해서 `dfs.datanode.data.dir`에 나열한다 (JBOD)
- 디렉터리 하나가 볼륨 하나. 디스크 하나가 고장 나면 그 볼륨의 블록만 잃는다
- 디스크 1개 고장에 DataNode 전체를 내릴지, 남은 디스크로 계속 돌릴지는 `dfs.datanode.failed.volumes.tolerated`가 정한다

```xml
<property>
  <name>dfs.datanode.data.dir</name>
  <value>/data01/hdfs,/data02/hdfs,/data03/hdfs</value>
</property>
```

## 재복제가 시작되는 시점

| 상황 | 조건 | 재복제 시작 |
| --- | --- | --- |
| 디스크만 고장, DataNode는 살아 있음 | `failed.volumes.tolerated` ≥ 고장 디스크 수 | 감지 후 수 초~수 분 |
| 디스크 고장이 허용치를 넘어 DataNode가 스스로 종료 | 고장 디스크 수 > tolerated | 거의 즉시 (`FATAL_DISK_ERROR` 보고) — [고장 판정 이후 처리](#고장-판정-이후-처리) |
| DataNode 전체가 내려감 (보고 없이) | 서버 장애, 전원·네트워크 단절 | 약 10분 30초 후 (Dead 판정, 기본값일 때) |

### 디스크만 고장

```
I/O 오류 → 볼륨 검사 → 고장 볼륨 제외
  → 하트비트·블록 리포트로 NameNode에 보고
  → NameNode가 해당 블록을 under-replicated로 분류
  → 3초 주기 스케줄러(dfs.namenode.redundancy.interval.seconds)가 복사 배정
```

- 감지만 되면 사실상 바로 시작된다
- 감지는 주로 실제 I/O 오류로 일어난다. 거의 안 쓰는 디스크는 감지가 늦을 수 있다 (추정)

### DataNode 전체가 내려감

| 하트비트 끊긴 뒤 | 상태 | 재복제 |
| --- | --- | --- |
| 약 30초 | Stale — 읽기·쓰기 대상에서 우선 제외 | 안 함 |
| 약 10분 30초 (기본값일 때) | Dead | 시작 |

```
Dead 판정 = 2 × dfs.namenode.heartbeat.recheck-interval (5분)
          + 10 × dfs.heartbeat.interval (3초)
          = 10분 + 30초
```

- 10분 30초는 위 두 설정의 **기본값일 때** 시간이다. 값을 바꾸면 달라진다 (NameNode의 `HeartbeatManager`가 마지막 하트비트 이후 이 시간이 지나면 Dead로 판정)
- 잠깐 재시작하는 노드 때문에 대량 복사가 일어나지 않게 기다리는 것
- 기본값일 때 10분 30초 안에 복귀하면 재복제하지 않는다
- 디스크 교체처럼 계획된 작업은 노드를 **Maintenance** 상태로 두면 정해진 시간 동안 재복제 없이 작업할 수 있다

## 디스크 고장은 누가 언제 감지하나

관리자가 실행하는 작업이 아니라 **DataNode 프로세스가 자동으로** 한다.

| 컴포넌트 | 역할 |
| --- | --- |
| StorageLocationChecker | 기동 시 데이터 디렉터리 전체 검사 |
| DatasetVolumeChecker | 운영 중 볼륨 검사 (비동기) |
| DiskChecker | 실제 검사 — 디렉터리 존재·권한, 작은 파일 쓰기/읽기 |
| FsDatasetImpl | 고장 볼륨 제거, 그 블록을 목록에서 삭제 |

StorageLocationChecker와 DatasetVolumeChecker는 **언제 검사할지**를 정하고, 실제 검사는 둘 다 **DiskChecker**를 불러 수행한다.

```
기동 시 ──▶ StorageLocationChecker ─┐
                                    ├─▶ DiskChecker (실제 검사: 디렉터리 존재·권한, 파일 쓰기/읽기)
운영 중 ──▶ DatasetVolumeChecker ───┘
```

| 시점 | 내용 |
| --- | --- |
| ① 기동 시 | 모든 디스크 검사. 고장 수가 허용치를 넘으면 DataNode가 뜨지 않음 |
| ② 운영 중 I/O 오류 (주 경로) | 블록 쓰기(BlockReceiver)·읽기(BlockSender) 예외 → 해당 볼륨 검사 요청 |
| ③ 간접 발견 | Block Scanner(3주 주기 체크섬 검증), Directory Scanner(6시간 주기 디스크↔메모리 비교) |

②는 **고정 주기가 없다.** 타이머로 N분마다 도는 구조가 아니라, I/O 오류가 날 때 그때그때 요청받아 검사한다 (on-demand). 그래서 거의 안 쓰는 디스크는 트리거가 안 걸려 ③으로만 발견된다.

②의 안전장치:

- 같은 볼륨은 15분(`dfs.datanode.disk.check.min.gap`) 안에 다시 검사하지 않는다 — 오류 폭주 시 검사 폭주 방지
- 검사가 10분(`dfs.datanode.disk.check.timeout`)을 넘기면 고장으로 판정한다 — 응답 없는(hang) 디스크 대비

## 고장 판정 이후 처리

```
고장 볼륨 제외 + 블록 목록에서 삭제
        │
        ├─ 고장 수 ≤ tolerated → 남은 디스크로 운영, 블록 리포트 → NameNode 재복제 시작
        │
        └─ 고장 수 > tolerated → NameNode에 FATAL_DISK_ERROR 보고 → DataNode 스스로 종료
                                   │
                                   ├─ ① 보고 전달됨   → NameNode가 노드 즉시 제거 → 재복제 시작
                                   └─ ② 보고 전달 실패 → 하트비트 만료, 약 10분 30초(기본값) 뒤 Dead → 재복제 시작
```

- **디스크 고장 탐지와 종료 결정은 DataNode 자신**이 한다. NameNode가 DataNode를 죽이는 구조가 아니다
- NameNode는 ① 오류 보고 또는 ② 하트비트 만료로 노드가 죽은 것을 안다
- ①은 Hadoop 소스(`NameNodeRpcServer.errorReport`)를 기억해서 적은 것이고 원문과 대조하지 않았다 (추정). NameNode 로그에 `Fatal disk error on <노드>`가 찍히는지로 확인

### 예시 — 디스크 4개, tolerated = 2, 복제 계수 3

| 순서 | DataNode | NameNode |
| --- | --- | --- |
| 디스크 1 고장 판정 | 볼륨 제외, 계속 운영 (1 ≤ 2) | 블록 리포트 → 디스크 1 블록 재복제 |
| 디스크 2 고장 판정 | 같음 (2 ≤ 2) | 디스크 2 블록 재복제 |
| 디스크 3 고장 판정 | 3 > 2 → `FATAL_DISK_ERROR` 보고 후 종료 | 노드 제거 → 디스크 3·4 블록 재복제 |

**얼마 뒤에 죽나** — 종료는 판정 즉시다. 시간을 정하는 건 세 번째 디스크가 **고장으로 판정되기까지**다.

| 고장 형태 | 판정까지 |
| --- | --- |
| I/O 오류가 바로 나는 고장 | 거의 즉시 (비동기 볼륨 검사 수 초) |
| 응답 없이 멈추는(hang) 고장 | 최대 10분 (`dfs.datanode.disk.check.timeout`) |
| 거의 안 쓰는 디스크 | I/O가 일어날 때까지 감지 안 됨 (Block Scanner 3주, Directory Scanner 6시간) |

**복제본 3개로 돌아오나** — 그렇다. 노드가 제거되면 그 노드의 모든 블록이 2/3(under-replicated)가 되고, 재복제 스케줄러가 남은 복제본을 다른 노드로 복사해 3개로 맞춘다.

- 정상인 디스크 4의 블록도 노드가 빠지면 재복제 대상이다
- 복제본은 rack awareness로 다른 노드·랙에 있으므로, 한 노드의 디스크가 전부 고장 나도 손실은 없다. 같은 블록의 나머지 두 복제본이 있는 노드까지 동시에 죽어야 손실
- 디스크 교체 없이 재시작하면 기동 검사에서 고장 3개 > 2라 DataNode가 뜨지 않는다
- 교체 후 다시 붙이면 일부 블록이 4개가 된다 → over-replicated로 보고 NameNode가 남는 복제본을 지운다
- `tolerated`는 볼륨 수보다 작아야 한다 (볼륨 4개면 0~3 또는 -1). 볼륨 수 이상이면 DataNode가 기동하지 못한다

## 재복제 진행 속도

한 번에 다 복사하지 않고 주기마다 나눠서 진행한다.

| 항목 | 설정 | 기본값 |
| --- | --- | --- |
| 우선순위 | 복제본이 1개만 남은 블록부터 | - |
| 주기당 배정량 | 살아 있는 노드 수 × `dfs.namenode.replication.work.multiplier.per.iteration` | 2 |
| 노드당 동시 복사 수 | `dfs.namenode.replication.max-streams` | 2 |

- 디스크 하나에 수 TB가 있었다면 수십 분~몇 시간 걸릴 수 있다
- 진행 상황은 `hdfs dfsadmin -report`의 under replicated 블록 수로 확인
- 속도를 올리는 설정은 [HDFS Block 전송 동시성 튜닝](hdfs-block-transfer-concurrency-tuning.md) 참고

## 관련 설정

`hdfs-site.xml` (DataNode)

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `dfs.datanode.failed.volumes.tolerated` | 0 | 허용할 고장 디스크 수. 0이면 1개만 고장 나도 DataNode 종료. 3.1부터 -1(1개라도 살아 있으면 운영) 가능 |
| `dfs.datanode.disk.check.min.gap` | 15m | 같은 볼륨 재검사 최소 간격 |
| `dfs.datanode.disk.check.timeout` | 10m | 검사가 이 시간을 넘으면 고장 판정 |
| `dfs.datanode.scan.period.hours` | 504 | Block Scanner 주기 (3주) |
| `dfs.datanode.directoryscan.interval` | 21600 | Directory Scanner 주기 (초, 6시간) |

`hdfs-site.xml` (NameNode)

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `dfs.heartbeat.interval` | 3s | 하트비트 주기 |
| `dfs.namenode.heartbeat.recheck-interval` | 300000ms | Dead 판정 계산에 쓰는 재확인 간격 |
| `dfs.namenode.redundancy.interval.seconds` | 3s | 재복제 스케줄러 주기 |

예시 — 디스크 12개 노드에서 2개까지 버티기 (DataNode 재시작 필요):

```xml
<property>
  <name>dfs.datanode.failed.volumes.tolerated</name>
  <value>2</value>
</property>
```

## 확인과 복구

확인:

- NameNode 웹 UI의 **Datanode Volume Failures** 탭
- DataNode JMX의 `NumFailedVolumes`
- DataNode 로그의 볼륨 관련 ERROR/WARN

디스크 교체 후 재등록 — 재시작 없이 핫스왑:

```bash
# dfs.datanode.data.dir 확인·수정 후
hdfs dfsadmin -reconfig datanode <datanode호스트>:9867 start
hdfs dfsadmin -reconfig datanode <datanode호스트>:9867 status
```

- `-reconfig`는 운영 설정 변경이므로 영향 범위를 확인한 뒤 실행

## 관련 문서

- [HDFS Block 전송 동시성 튜닝](hdfs-block-transfer-concurrency-tuning.md)
- [DataNode 종료 방법](datanode-shutdown-methods.md)
- [Decommission 설정](decommission-configuration.md)
- [Hadoop Disk I/O 부하](hadoop-disk-io-load.md)
