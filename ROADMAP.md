# Yggdrasil 로드맵
기준일 2026-12-28.

## 이 문서를 읽는 법

각 제품 절은 네 가지 상태 어휘로 작업을 분류한다.

- **최근 완료**: 기본 브랜치(default branch)에 병합된 작업.
- **지금·다음**: 명명된 다음 단계 작업.
- **보류 (재개 조건)**: 명시된 재개 조건이 충족될 때까지 미룬 작업, 또는 확약 없는 후보.
- **설계상 하지 않음**: 의도적으로 제외한 항목.

이 조직의 어떤 소프트웨어도 실제 공장에서 실행된 적이 없다. 게이트와 시뮬레이터는 공장의 동작이 아니라 거버넌스 루프를 검증한다. 각 항목은 근거 문서로 연결된다. 연결된 문서의 수치와 이 문서의 내용이 다를 때는 연결된 문서가 우선한다.

## 제품 간 경계

제품 사이에 공유 코드는 없다. 제품들은 공유 라이브러리 없이 오직 공개 계약(파일, Sparkplug B, OPC UA)으로만 결합한다.

| 제품 | 역할 | 저장소 |
| :--- | :--- | :--- |
| Bifrost (Heimdall 포함) | 거버넌스 코어. 스키마 호환성, 공정 사양 적합성, git 출처 검증, 기본 거부 명령 인가, 앵커드 활성화 원장. Heimdall은 런타임 쓰기 경계 데몬. | [yggdrasil-iiot/bifrost](https://github.com/yggdrasil-iiot/bifrost) |
| Mimir | 설계 시점 생산자. OPC UA 타입 브라우징 및 벤더 설정 해석 스냅샷 발행. | [yggdrasil-iiot/mimir](https://github.com/yggdrasil-iiot/mimir) |
| Tyr | PLC별 접근 정의와 상위 의미 매핑 작성·검토 작업대. | [yggdrasil-iiot/tyr](https://github.com/yggdrasil-iiot/tyr) |
| Muninn | 거버넌스된 정의 검증 후 OPC UA 인스턴스 데이터를 Sparkplug B / MQTT로 UNS에 공급. | [yggdrasil-iiot/muninn](https://github.com/yggdrasil-iiot/muninn) |
| Huginn | 수동 관측. 패킷과 로그를 정책과 대조해 미선언 통신 보고. | [yggdrasil-iiot/huginn](https://github.com/yggdrasil-iiot/huginn) |
| Vor | MCP 서버 및 에이전트 명령 제안 서명. | [yggdrasil-iiot/vor](https://github.com/yggdrasil-iiot/vor) |
| Forseti | 공정 샘플과 스테이션 점유 결합, 품질 사고 영향 단위 판정. | [yggdrasil-iiot/forseti](https://github.com/yggdrasil-iiot/forseti) |
| Hermod | 엔진 중립, 계약 기반 durable saga 플랫폼으로 IT/OT 통합 트랜잭션 관리. | [yggdrasil-iiot/hermod](https://github.com/yggdrasil-iiot/hermod) |
| Sindri | 작은 MES. 작업지시, 스테이션 점유, 품질 사건, 자재 계보 기록과 작업 허가 발급 | [yggdrasil-iiot/sindri](https://github.com/yggdrasil-iiot/sindri) |
| Idavoll | 공장 3D 장면(OpenUSD)의 설비가 Bifrost에서 승인된 정의와 맞는지 검사하고 웹 브라우저에서 보여 주는 뷰어 | [yggdrasil-iiot/idavoll](https://github.com/yggdrasil-iiot/idavoll) |

## 흐름별 현황

Forseti 구현 단계:

- 0단계 스펙 v13 (forseti) — 완료 2026-11-06
- 1단계 Bifrost 매핑 계약 2.27.0, 귀속·영향 규칙 — 완료 2026-11-07
- 2단계 Tyr 규칙 작성 — 완료 2026-11-08
- 3단계 엔진 독립 코어와 독립 오라클 — 완료 2026-11-14
- 4단계 Bifrost 시뮬레이터 `Line2` — 완료 2026-11-14
- 5단계 라이브 루프 — 완료 2026-11-16
- 6단계 Flink 어댑터, 재생 게이트, 대조군 — PR 1~7 병합 2026-11-19
- 7단계 Kafka Streams 작업 — 미착수
- 8단계 두 엔진 비교 — 미착수
- 9단계 Bifrost ENTERPRISE.md·INTEGRATION.md 문서 — 미착수

통합 실행:

[yggdrasil-iiot/yggdrasil-integration](https://github.com/yggdrasil-iiot/yggdrasil-integration)은 `stack-lock.json`에 제품 커밋과 이미지 다이제스트를 고정하고 각 제품의 jar, CLI, HTTP API를 블랙박스로 실행한다. 제품 저장소는 이 저장소를 호출하지 않으며, 이 저장소에는 계약 원본과 제품 코드가 없다. 2026-12-16에는 Bifrost, Muninn, Hermod, 트윈에 걸친 서명 시험 자료 E11이 추가됐다. E12 릴리스 후보는 잠금 하나로 E01~E11 11개 항목을 실행하며, 2026-12-20에 갱신한 잠금(Tyr·Bifrost P4-F D단계)에서는 E02 교차 연결을 포함해 11개 항목이 모두 통과한다.

게이트 세 개를 추가했다 (2026-12-27). E14는 Sindri가 내보낸 기록으로 Forseti가 영향 차량을 판정하는 경로를 확인한다. E15는 작업지시가 없는 체결 프로그램 변경 명령을 Heimdall이 거절하고, 작업지시가 있으면 적용하는지 확인한다. E16은 체결기 100대 라인을 설비 대장에서 시작해 명령이 적용되는 상태까지 올리고, 걸린 시간과 사람이 고친 칸 수를 기록한다.

게이트 두 개를 추가했다(2026-12-27). E17은 화면 없이 프레스·차체·도장·의장을 거친 차량 여덟 대의 계보를 Sindri 기록과 트윈 버퍼 기록으로 대조한다. E18은 도장 차체가 승인된 보관 레인 네 개와 리프트를 거쳐 조립 라인으로 이동하는 순서와 시각을 확인하고, 같은 설비의 3D 장면이 판정한 장면과 일치하는지 검증한다. E15에는 작업 허가와 다른 차종의 체결 프로그램을 선택하는 명령이 거절되는지 확인하는 단계를 더했다.

게이트 한 개를 추가했다(2026-12-27). E19는 프레스·차체·도장에서 발생한 품질 사건이 어느 차량과 관련 있는지 확인한다. 프레스와 도장 부스는 Sindri가 계보로, 용접 로봇은 Forseti가 용접 셀 점유와 로봇 신호로 답하고, 수기 정답과 대조한다.

E20 게이트를 추가했다(2026-12-27). E20에서는 차량 여덟 대가 승인 릴리스 하나로 프레스·차체·도장·보관장·조립을 한 번의 실행에서 지난다. 체류 57구간을 손으로 쓴 정답과 초 단위로 대조하고, 3D 장면과 재생 기록이 이 실행과 같은지도 확인한다.

게이트 세 개를 추가했다(2026-12-27). E21은 쓰기 경계와 태그 이력을 확인하는데, Heimdall이 작업지시 없는 변경을 막고 Sindri의 허가가 있는 변경만 적용한 뒤 정비 패널이 명령 없이 같은 태그를 바꾸면 Bifrost가 원장에 있는 변경과 없는 변경을 가려낸다. E22는 제어기 통신을 본뜬 기록에서 Bifrost가 승인 릴리스로 만든 통신 정책에 없는 주소의 요청 세 건을 Huginn이 선언에 없는 통신으로 찾아내는지 확인한다. E23은 트윈이 OPC UA로 도장 차체 보관장을 읽다가 모르는 사이에 막힌 레인이 생기면 해당 레인을 알리고 검토를 제안하는지 살핀다. 기존 E20에는 품질 사건을 더해 Sindri가 용접 셀에 있던 차량 여섯 대를, Forseti가 로봇이 작업한 세 대를 각각 짚어내는지 확인한다. Forseti의 판정은 모든 컷에서 오라클과 일치한다.

게이트 E24를 추가했다(2026-12-28). 체결기, 스테이션, 믹서가 섞인 라인을 설비 대장 하나로 올려 Heimdall 하나로 몇 시간 운전하며, 도중에 Heimdall을 강제 종료하고 브로커를 재시작한다. 운전이 끝나면 설비가 실제로 받은 선택, 서명된 명령 원장, 태그 이력이 일치하는지 확인한다.

사이트 도입:

라인 하나를 올리는 순서는 다음과 같다.

1. Tyr이 설비 대장(CSV)과 설비 유형 정의로 제출 묶음을 만든다.
2. Mimir의 `preflight`가 묶음을 실행 중인 서버와 대조해 틀린 주소와 인증서를 짚는다.
3. Bifrost가 승인하고 발행한다.
4. Bifrost의 `gates edge-kit`이 발행본에서 엣지 설치 폴더를 만들고 점검한다. 권한 표는 빈 채로 나오며 사람이 채운다.

Tyr 종료:

Tyr는 2026-12-20에 P4-F A~D단계를 마쳤고, 2026-12-21에 개발을 중단했다. 계획에 남은 미결 항목은 실제 제품 자료나 실제 현장·운영 환경이 필요하거나 범위 밖으로 남겨 둔 일반화 항목이어서 일부러 열어 두었다. 자세한 내용은 [docs/CLOSURE.md](https://github.com/yggdrasil-iiot/tyr/blob/main/docs/CLOSURE.md)에 있다. 종료 뒤 매핑 계약 2.30.0·2.31.0 지원과 설비 대장에서 라인 작업본을 만드는 명령을 추가했다 (2026-12-26~27).

## 제품별 로드맵

### Bifrost (Heimdall 포함)

거버넌스 코어. 스키마 호환성, 공정 사양 적합성, git 출처 검증, 기본 거부 명령 인가, 앵커드 활성화 원장을 맡는다. Heimdall은 그 안의 런타임 쓰기 경계 데몬이다. Java 17, Maven 기반으로 동작한다.

**최근 완료**
- 승인 증명(Rego v1, in-toto/DSSE)과 레시피 발행 증명(SLSA v1), 활성화를 발행에 연결 (2026-10-29~30).
- 서명된 헤드의 신선도 규칙, 90일 만료 (2026-10-31).
- 계약 2.23.0 ISA-95 설비 계층, 2.24.0 파생 지표 정의 (2026-10-31, 2026-11-01).
- 거버넌스된 읽기(M1)와 AI 에이전트의 거버넌스된 쓰기(M2): 시뮬레이터 Method, 명령 제안과 `gates command approve|verify`, OPA `command_method`, Heimdall `op=method`, 게이트 M1–M7 (2026-11-02~03).
- 엣지 신원·명령 바인딩 1~5단계: 서버 신뢰, 계약 2.25.0 명령 바인딩, Heimdall을 독립 Sparkplug 명령 노드로 분리, `endpointRef` 2.26.0 (2026-11-04~05).
- Forseti 1단계 매핑 계약 2.27.0 (2026-11-07).
- Forseti 4단계 시뮬레이터 `Line2`(스테이션 3개, 너트러너, 값 제어) 및 `Line2` 스테이션·공구 모델 승인·발행 (2026-11-14).
- 패키지 이름을 `yggdrasil.*`로 통일 (2026-11-10, 모든 저장소 공통).
- Heimdall 서명 요구 기본 활성화, 명령 엣지 정책·`policy-eval` 게이트, 브로커 단절 중에도 Heimdall 실행 유지 (2026-12-15~16).
- B2 서명 픽스처 생성기: 서명된 Muninn UDT·계층 픽스처, HiveMQ CE 고정 (2026-12-15~17).
- Huginn 연동 케이스 HU-01·HU-02, 합성 캡처와 CI (2026-12-16).
- Tyr 매핑 계약 2.28.0·2.29.0: Tyr 해석 근거 수신과 자체 코드 검증, 지원 규칙으로 2.29.0 허용 (P4-F D2a, D2b) (2026-12-17~20).
- 매핑 계약 2.30.0 장면 대응표(`scene-binding`) (2026-12-26).
- 매핑 계약 2.31.0 작업지시 요구, 명령 제안 v3, 작업지시 없는 명령을 `command.workorder.required`로 거절하는 게이트 (2026-12-27).
- 명령 판정 속도 개선 및 동시 명령을 대상 설비별로 처리하는 Heimdall 수정 (2026-12-27).
- 발행본에서 엣지 설치 폴더를 만드는 `gates edge-kit`, [docs/EDGE-KIT.md](https://github.com/yggdrasil-iiot/bifrost/blob/main/docs/EDGE-KIT.md) (2026-12-27).
- 태그 이력에서 기록된 태그와 명령 원장을 연결하는 기능 추가 (2026-12-27).
- Heimdall 명령 원장 끝에 엣지 서명 헤드 추가. 기록이 지워지면 모든 명령을 거절하고 `gates command-log audit`가 유실을 알림. 명령마다 당일 기록을 다시 읽던 동작 제거 (2026-12-27).
- 승인 릴리스의 데이터 스트림을 통신 정책에 넣는 기능 추가 (2026-12-27).
- 태그 이력 조회가 메시지 전체 대신 다이제스트만 메모리에 유지하도록 변경. 메모리가 부족하면 감사 결과와 다른 종료 코드 반환 (2026-12-27).
- 브로커 재시작마다 Heimdall에 종료되지 않는 스레드가 남던 결함 수정 (2026-12-28).

**지금·다음**
- Forseti 9단계 문서(`ENTERPRISE.md`, `INTEGRATION.md`).

**보류 (재개 조건)**
- `commandBindingRef` (재개 조건: 중복 명령 엣지).
- 아직 구현하지 않은 항목: 기존 NCMD 쓰기·호출 경로를 OPA로 통합, 다중 입력 Method, 공유 예약, 명령 break-glass, 결과 대사.
- [Enterprise 보드](https://github.com/yggdrasil-iiot/bifrost/blob/main/docs/ENTERPRISE.md) 14개 축 현황:

| 축 | 상태 | 남은 것 |
| :--- | :--- | :--- |
| 1 다중 사이트 권한 | 구현 | — |
| 2 사이트로 거버넌스 전파 | 구현 | 경계 있음: 사이트의 다음 Heimdall 재시작 때 적용 |
| 3 연결이 끊겨도 사이트 운영 | 구현 | — |
| 4 위변조 탐지·내부자 롤백 | 구현 | 서명된 헤드로 명령 원장 끝부분 삭제 탐지. 가동 중인 엣지는 봉인한 뒤부터 적용. 파일과 헤드를 함께 되돌린 것은 엣지 밖 증인 기록과 대조하는 감사로 확인함 |
| 5 통신 경로 목록(IEC 62443 SR 6.2) | 부분 구현 | 빈도, 소유자, TCP 이외 통신 경로 없음 |
| 6 신원 수명주기 | 보류 | 실제 하드웨어의 두 번째 사이트, 또는 첫 인증서 만료 |
| 7 공급망·EU CRA | 부분 구현 | 취약점 처리 절차 없음 |
| 8 기존 현장의 벤더 다양성 | 부분 구현 | 인입 어댑터만 있음 |
| 9 AAS/IDTA 적합성 | 보류 | IDTA 서브모델 템플릿을 요구하는 고객 |
| 10 인증서 만료·키 교체 | 부분 구현 | CA·등록 절차 없음 |
| 11 대규모 감사 조회 | 실측 | 통합 게이트 E24가 몇 시간 분량의 명령 원장과 태그 이력으로 감사 조회 시간 측정. 하루가 넘는 기간과 여러 라인을 합친 조회는 미측정 |
| 12 쓰기 경로 독점 | 부분 구현 | 벤더 서버·네트워크 설정은 사이트 몫, Modbus/TCP는 강제하지 않음 |
| 13 거버넌스 모델 대 벤더 런타임 | 부분 구현 | 실시간 가져오기 없음, 생성 방향 없음, Kepware 어댑터 없음 |
| 14 에이전트의 거버넌스된 쓰기 | 부분 구현 | 전체 검사는 Method 경로에만 적용 |

### Mimir

설계 시점 생산자. OPC UA 타입 공간을 브라우징해 AAS 정렬 UDT 정의를 도출하고, 벤더 설정의 유일한 해석기로서 해석 스냅샷(계약 1.0.0, 1.1.0)을 발행한다.

**최근 완료**
- Ignition 8.3 태그 내보내기 해석기 (2026-10-28).
- 모르는 제품 버전 거부(`--product-version`), 브라우징 시 NodeId와 namespace URI 보존 (2026-10-30).
- [VENDOR-INTERPRETATION.md](https://github.com/yggdrasil-iiot/mimir/blob/master/docs/VENDOR-INTERPRETATION.md)에 제3자 내보내기 10건의 정확도 공개.
- MI-01과 MI-02의 Mimir 측 P2 회귀 게이트 `scripts/run-p2-regression-gate.sh`, CI 마지막 단계 실행 (2026-12-16~17).
- 제출 묶음을 실행 중인 OPC UA 서버와 대조하는 `preflight` (2026-12-27).

**지금·다음**
- Bifrost와의 대사 연결.
- 스냅샷 이력·비교·되돌리기.

**보류 (재개 조건)**
- Kepware, BEAN PIO / TAG MANAGER 해석기 (재개 조건: 내보내기 자료 확보).
- 실시간 읽기 (아직 계획 없음).
- 호출 가능한 Method 정의 도출 (Vor의 M3 전망).

### Tyr

PLC별 접근 정의와 상위 의미의 매핑을 작성하고 검토하는 작업대. Bifrost에 파일로 제출하며 승인 권한은 없다. Python 기반으로 동작한다.

**최근 완료**
- 스냅샷 인입과 계약 1.1.0 소비.
- AAS 내보내기.
- ISA-95 계층 작성 화면 (2026-10-31).
- 파생 지표 정의 (2026-11-02).
- 명령 바인딩, `endpointRef`와 인증서 가져오기 (2026-11-04~05).
- Forseti 귀속·영향 규칙 작성 (2026-11-08).
- 실제 `format.schemaSha256`과 사고 토픽 `quality.incidents`를 반영한 규칙 번들 재작성(스테이션 3개) (2026-11-11).
- `Line2` 배치 변형 번들 4개 추가 (2026-11-14).
- 제출 시 미지원 시간 정책 거부, Mimir·Tyr 간 E02 발행 체인 검증 (2026-12-16~17).
- P4-F A~D단계: 해석 사이드카, 생성 계약 2.3.0~2.16.0, 해석·체인 화면, 와이어 2.29.0 해석 근거, 저장된 후보 1건 채택·제출 (2026-12-17~20).
- 종료 기록 [docs/CLOSURE.md](https://github.com/yggdrasil-iiot/tyr/blob/main/docs/CLOSURE.md) (2026-12-21).
- 매핑 계약 2.30.0·2.31.0 지원 (2026-12-26~27).
- 설비 대장에서 라인 작업본과 제출 묶음 생성 (2026-12-27).
- 프레스·차체·도장 설비 12개를 담은 계층과 용접 셀 귀속·영향 규칙 예제 묶음 (2026-12-27).
- 승인된 정의에 명령이 바꾸는 태그를 명시하도록 확장 (2026-12-27).
- 라인 도입 도구의 설비 유형 정의에 명령이 바꾸는 신호 선언 지원. 새로 올린 라인도 태그 이력에서 태그 변경을 명령과 대조함. 신호별 신선도 기준 개별 설정 지원 (2026-12-27).

**보류 (재개 조건)**
- P4-F E단계(제품 해석기, Mimir 작업)와 F단계(현장 가치 검증) (재개 조건: 실제 제품 자료와 현장).
- Tyr 추가 개발 (재개 조건: `CLOSURE.md`의 재개 조건 충족).

**설계상 하지 않음**
- 장치 통신, 외부 SQL, 쓰기 실행, 런타임 활성화, 승인.

### Muninn

거버넌스된 정의의 바이트를 검증한 뒤 OPC UA 인스턴스 데이터를 Sparkplug B / MQTT로 UNS에 공급한다.

**최근 완료**
- ISA-95 `--hierarchy` 장치 경로, 지속 Sparkplug B 3.0 세션 `--session` (2026-11-01).
- 샘플에 OPC UA 상태 코드와 원본 시각 포함 (2026-11-02).
- birth 이전 Bifrost 발행자 증명, Bifrost 정책의 발행자 `publish` 권한, `--hierarchy`의 Bifrost 승인·헤드 증명 검증 (2026-12-15).
- 입력별로 이름을 지정해 허용하지 않으면 미서명 입력 기본 거부 (2026-12-15).
- Q-wire v1 계약과 명시된 결측값 전송 (2026-12-15~16).
- CI의 서명된 Bifrost 입력·헤드 하한 E03 게이트, 발행·쓰기 전 비-UDT 정의 거부 (2026-12-16~17).
- `--reconnect` 지정 시 브로커 연결이 끊겨도 세션 샘플링 유지·재연결 및 Q-wire v2 샘플 번호 부여 (2026-12-25).
- `--store` 지정 시 샘플을 디스크에 보관해 장애 중 미전달 샘플 재전송, `--confirm` 지정 시 별도 프로세스가 Kafka에 저장된 샘플을 알리면 나머지 재전송. `--store`는 재시작 사이 `bdSeq`도 유지 (2026-12-25).
- 브로커 재시작 중 연결 시도 시 종료되지 않는 스레드가 남던 문제 수정 (2026-12-28).

**보류 (재개 조건)**
- [Muninn README](https://github.com/yggdrasil-iiot/muninn/blob/master/README.md)에 명시된 현재 한계:
  - 재연결, 디스크 저장·재전송, 저장 확인은 모두 기본 비활성화이며 모든 현재값 소비자가 재전송 표시를 구분할 수 있을 때만 활성화.
  - 송출 검증은 구조와 타입까지이며, 범위 검증은 하지 않음.
  - 출처 검증은 기본으로 Bifrost 발행자 증명을 요구하지만, Bifrost 활성화 원장에서 활성화된 버전인지는 확인하지 않음.
- [재연결·재전송 설계서](https://github.com/yggdrasil-iiot/muninn/blob/master/docs/design/2026-12-24-reconnect-store-forward.md)에 명시된 현재 한계:
  - Muninn 자체가 중단된 구간의 샘플 미복구.
  - 브로커 큐 크기와 저장소 한도는 현장 실측이 아닌 초기값.

### Huginn

수동 관측 도구. pcap에서 Modbus/TCP·S7comm을 해독하고, Zeek ICSNPP 로그에서 S7comm-plus를 읽어 선언된 통신 정책과 대조해 미선언 통신을 보고한다. 통신을 차단하지 않는다.

**최근 완료**
- Modbus/TCP·S7comm 해독과 프로토콜별 커버리지 (2026-09).
- Bifrost에서 정책 생성 (2026-09-10).
- Zeek ICSNPP 로그 입력과 S7comm-plus (2026-11-01).

**보류 (재개 조건)**
- 실시간 캡처를 입력 어댑터로 사용 (후보).

**설계상 하지 않음**
- [Huginn README](https://github.com/yggdrasil-iiot/huginn/blob/master/README.md)에 명시된 항목:
  - 능동 스캔.
  - 자동 차단 및 교정.
  - OPC UA 및 Sparkplug 해독.
  - pcap에서 S7comm-plus 해독.
  - TCP 공백 뒤 재동기화.
  - 게이트웨이 뒤 unit-ID별 판정.

### Vor

MCP 서버. 도구는 `read_governed` 하나다. 발행된 Bifrost 릴리스에 묶인 값과 Muninn의 실시간 샘플로 답하거나 결정적으로 거절한다. 내장 LLM은 없다. `vor-propose`가 에이전트 명령 제안에 서명한다.

**최근 완료**
- M1 거버넌스된 읽기 (2026-11-02).
- M2 거버넌스된 쓰기 (2026-11-03).
- 엣지 신원 바인딩 (2026-11-05).
- 유한하지 않은 샘플 값 `invalid-value`로 거부, Q-wire 결측값 읽기 및 거부 (2026-12-15~16).
- Vor 게이트 E04: 승인된 매핑·rebirth 검증 및 전체 서명 실행 (2026-12-16).
- E06 품질 게이트 `scripts/e06_quality_gate.py` 및 CI 워크플로 (2026-12-16).
- Q-wire v2 재전송 샘플을 현재값 캐시에서 제외 (2026-12-24).

**지금·다음**
- M3(Mimir의 Method 정의 도출) 전망.

**보류 (재개 조건)**
- [M1 스펙](https://github.com/yggdrasil-iiot/vor/blob/main/docs/superpowers/specs/2026-11-01-vor-m1-governed-read-design.md)과 [M2 스펙](https://github.com/yggdrasil-iiot/vor/blob/main/docs/superpowers/specs/2026-11-02-vor-m2-governed-write-design.md)의 열린 설계 질문:
  - 다중 입력의 시각 차이 정의.
  - record-mapping 읽기 (런타임 없음).
  - 신뢰할 수 있는 엣지 시계.
  - 결과를 알 수 없는 명령의 대사.
  - 중복 명령 엣지.
- 아직 구현하지 않은 항목: 읽기 인가(OPA), 운영용 PKI/HSM, 다중 인자 Method, 재시도, 분산 예약.

### Forseti

공정 샘플과 스테이션 점유를 이벤트 시각으로 결합(1단계)하고, 늦게 도착한 품질 사고를 그 증거와 대조해 영향받은 단위를 판정(2단계)한다. Apache Flink와 Kafka Streams 두 엔진에 같은 게이트로 구현할 계획이다. 공장 쓰기 경로는 없다.

**최근 완료**
- [스펙 v13](https://github.com/yggdrasil-iiot/forseti/blob/main/docs/superpowers/specs/2026-11-05-forseti-design.md) (2026-11-06).
- 3단계 엔진 독립 코어와 독립 오라클: 매 컷 오라클 대조 코어 게이트, 대조군 8개, CLI를 통한 기본·재생 세대 승격, [docs/CORE-GATE.md](https://github.com/yggdrasil-iiot/forseti/blob/main/docs/CORE-GATE.md) (2026-11-14).
- 5단계 라이브 루프: 실제 스택 OPC UA → Muninn → HiveMQ → 브리지 → Kafka 연동, 라이브 녹화 8개 커밋, 매 컷 코어와 오라클 일치, [docs/LIVE-LOOP.md](https://github.com/yggdrasil-iiot/forseti/blob/main/docs/LIVE-LOOP.md) (2026-11-16).
- 6단계 Flink 어댑터 PR 1(계획, 엔진 모듈, Flink 네이티브 시간 확인, 2026-11-15), PR 2(코어 순수 `CutAssembler`, 2026-11-15), PR 3(엔진 중립 재생 인터페이스, Kafka 재생 하네스, 2026-11-17) 병합.
- 6단계 Flink 어댑터 PR 4~7: Flink 잡, 주입과 대조군, 재시작 주입과 대조군 theta, 요구사항·엔진 적격 기록 (2026-11-17~19), 이후 게이트 수정 (2026-11-24~25).
- 서명된 라이브 픽스처, 엔진 실행 전 등록한 기준 대비 라이브 녹화 재생 (2026-12-16).
- 브리지의 Q-wire `missing_reason` 전달 및 1단계 거부 참조 기록 (2026-12-16~17).
- 브리지의 샘플 번호 및 재전송 표시 전달, `--reconnect` 지정 시 MQTT 재연결 (2026-12-25).
- S12·P4 규칙: 재전송으로 메워진 공백은 방문 불충분 사유에서 제외하고, `plc-stamped`에서는 시작이 관측되지 않은 방문을 불충분으로 판정 (2026-12-25).
- 코어(`--lineage` 지정 시)와 Flink(매 게이트 실행 시)의 OpenLineage 실행 이벤트 기록 (2026-12-25).
- 7개 출력 토픽의 ODCS 3.2.0 데이터 계약, 리니지 이벤트에 계약 버전·해시 포함 및 Flink 게이트의 계약 대비 출력 검증 (2026-12-25).
- 다른 시스템의 기록으로 녹화본을 조립하는 `recordings assemble` (2026-12-27).
- 브로커 재시작 중 연결 시도 시 종료되지 않는 스레드가 남던 문제와 연결 시도 중 브리지 중지 시 실행이 실패하던 문제 수정 (2026-12-28).

**지금·다음**
- 7단계 Kafka Streams 어댑터 (미착수).

**보류 (재개 조건)**
- 8~9단계 (위 흐름 참조).
- `forseti.lineage` 토픽 발행 및 리니지 저장소로 이벤트 전달.

**설계상 하지 않음**
- 공장 쓰기, 자동 보류·해제, 계보(genealogy), 실제 MES, HA/Kubernetes, Avro/Schema Registry.

### Hermod

엔진 중립, 계약 기반 durable saga 플랫폼으로 IT/OT 통합 트랜잭션을 다룬다. 블록 계약에서 멱등성, saga 보상, 사람 승인 게이트를 도출한다. Temporal과 Conductor에서 실행된다. Kotlin, JDK 21 기반이다. 생산 라인을 롤백하는 것이 아니라, 완료된 통합 단계의 보상과 사람 승인 게이트를 다룬다.

**최근 완료**
- 조직 합류 및 Apache-2.0 라이선스 적용 (2026-11-10).
- OPC UA 및 outbound emit 게이트가 `AWAITING_APPROVAL`을 기다리도록 수정 (2026-11-10).
- 적용 경로가 기본으로 Bifrost Heimdall을 거쳐 Sparkplug NCMD로 쓰도록 변경 (`HERMOD_APPLY_MODE=ncmd`).
- 서명된 NCMD 명령, Bifrost 발행자 증명 기본 필수 (2026-12-15).
- R01 실행 인스턴스, R02 NCMD 명령 추적 및 계약 (2026-12-15).
- 실행 인스턴스별 거버넌스 이벤트 원장과 H3 읽기 전용 복구 API (2026-12-16).
- E05 게이트(NCMD 대상·주체·보류 호출), E07/E08 게이트(트윈 연동 송출 복구·재실행, 서명 프로필), Gradle 테스트 워크플로 (2026-12-15~17).
- Conductor 엔진에서 게이트가 걸린 블록이 승인 게이트 이후 실행되도록 수정, H3 복구 스냅샷은 키별 최신 실행 세대 유지 (2026-12-22).
- 브로커 재시작 중 연결 시도 시 종료되지 않는 스레드가 남던 문제 수정 (2026-12-28).

**지금·다음**
- `docs/reference-architecture.md`를 Bifrost를 포함한 현재 구성으로 갱신.

**보류 (재개 조건)**
- [Hermod README](https://github.com/yggdrasil-iiot/hermod/blob/main/README.md)에 명시된 후보: PLC 커넥터, 인증서 기반 OPC UA 보안, Double 이외 타입 쓰기, 현장 장비 첫 실행, 게이트 스크립트용 상시 CI, 운영자 사용성 검증.
- 미검증 가설: 수요, 개발자가 아닌 사람의 saga 작성.

### Sindri

작업지시·점유·품질 사건·자재 계보를 추가만 하는 기록 파일 하나에 남기고 CloudEvents로 내보낸다. Bifrost가 승인한 설비 계층의 위치만 받는다. Python 기반이다.

**최근 완료**
- 작업지시·스테이션 방문·품질 사건·계보 기록 (2026-12-27).
- 작업지시에 공구별 체결 프로세스 지정 (2026-12-27).
- 작업 허가 발급과 Bifrost 명령 제안 공동 서명 (2026-12-27).
- 스키드, 도장 횟수, 차종별 체결 공정 기록 (2026-12-27).
- 프레스·용접·도장 작업의 위치와 시작 시각 기록, 이를 이용한 구역별 품질 사건 영향 차량 조회 (2026-12-27).

**지금·다음**
- 프레스·차체·도장·의장 네 공정으로 확장.

**설계상 하지 않음**
- 설비 id 생성.
- 설비에 직접 명령 전달.

### Idavoll

검사기가 장면과 Bifrost의 현재 릴리스를 대조하고 뷰어가 결과를 3D 화면에 표시한다. 뷰어는 판정하지 않는다.

**최근 완료**
- USD 결속 검사기와 3D 뷰어 (2026-12-26).
- 의장 라인 3D 장면 (2026-12-26).
- Forseti 판정에 따른 품질 문제 되감기 (2026-12-26).
- 장면 대응표 검사(규칙 2.0.0)와 맞바뀐 설비 보고 (2026-12-26).
- 작업지시 없는 명령이 거절되는 과정 재생 (2026-12-27).
- 도장 차체 보관장 레인·리프트 결속 레이어 및 합성 장면 검사(usd-composition 1.0.0) (2026-12-27).
- 도장 차체의 레인·리프트 경유 조립 라인 이동 재생과 둘째 차종(SUV) 지원 (2026-12-27).
- 프레스·차체·도장 3D 건물과 결속 레이어 (2026-12-27).
- 차량 여덟 대의 프레스부터 조립까지 전 공정 재생, 공정 표와 차량 따라가기 (2026-12-27).
- E20 게이트에서 재생 기록과 승인 파일을 실행 결과와 대조 (2026-12-27).
- 태그 이력 패널 추가 (2026-12-27).
- 공장 전체 품질 사건 보기 추가 (2026-12-27).
- 고유 주소를 가진 장면 다섯 개(막힌 명령, 바뀐 정의, 품질 추적, 선언에 없는 통신, 트윈과 다른 보관장)와 장면별 영상 녹화 도구 추가 (2026-12-27).
- [뷰어 공개 사이트](https://yggdrasil-iiot.github.io/idavoll/)와 [장면 영상 다섯 편](https://github.com/yggdrasil-iiot/idavoll/releases/tag/scene-videos-1) 공개 (2026-12-27).

**설계상 하지 않음**
- 승인.
- 설비 제어.

## 결정 대기

현재 대기 중인 결정 사항은 없다. [3단계 구현 계획](https://github.com/yggdrasil-iiot/forseti/blob/main/docs/superpowers/plans/2026-11-10-forseti-step3-core-and-oracle.md)의 미결 사항 4개는 유지관리자가 2026-11-11에 모두 결정했다.

## 표준 정렬

현재 다음 표준을 정렬해 적용한다.

- OpenLineage
- in-toto/DSSE
- SLSA
- ODCS
- UCUM
- ISA-95
- AAS

ENTERPRISE.md, INTEGRATION.md 및 Huginn README에 접점별 표준 형식을 명시하는 작업은 보류한다.

## 이 문서의 갱신

각 단계를 병합할 때 이 문서를 갱신한다. 테스트 횟수와 같은 수치는 이 문서에 나열하지 않으며, 각 저장소의 CI가 기준이다.
