# 보안 정책 (Security Policy) — Yggdrasil

본 문서는 자체 보안 정책을 별도로 유지하지 않는 Yggdrasil 조직 내 모든 저장소에 적용되는 기본 보안 정책(Default Policy)입니다.
**Bifrost**와 **Huginn**은 각 시스템의 고유한 위협 모델(Threat Model)을 반영한 개별 `SECURITY.md`를 보유하고 있으므로, 해당 프로젝트 분석 시에는 각 저장소의 정책 문서를 참조하십시오. 본 정책 문서는 조직 전반 및 특히 **Mimir (Mímir)**와 **Muninn**의 보안 통제를 규율합니다.

---

## 1. 프로젝트 성격 및 보증 범위

Yggdrasil은 IT↔OT 경계 거버넌스를 실증하기 위한 **시스템 아키텍처 참조 구현체(Systems-Architecture Reference Implementation)**입니다.
본 조직 내 어떠한 코드도 상용 패키지 레지스트리에 등록된 릴리스 바이너리가 아니며, 실제 생산 공장(Plant)에서 운용되는 제품이 아닙니다.
따라서 본 정책은 잠재적 취약점 제보에 대한 처리 및 대응 절차를 기술한 것이며, 상용 지원 계약(SLA)이나 유럽 사이버 복원력 법(EU Cyber Resilience Act)에 따른 CE 마킹 제조사의 취약점 처리 프로세스를 구성하지 않습니다.

---

## 2. 보안 취약점 제보 절차

보안 취약점 제보는 반드시 대상 저장소의 **GitHub 비공개 취약점 제보(Private Vulnerability Reporting)** 기능을 이용해 주십시오:
- 대상 저장소 상단 **Security** 탭 → **Report a vulnerability** 선택.
- 조직 내 모든 저장소에서 비공개 취약점 제보 기능이 활성화되어 있습니다.
- 실제 익스플로잇이 가능한 취약점을 공개 Issue나 토론 게시판에 등록하는 행위를 엄격히 금지합니다.

### 2.1 처리 프로세스 및 기대 수준
- **유지보수 체계**: 1인 메인테이너 기반 연구 프로젝트로 운영되며, 별도의 온콜(On-call) 교대 근무나 엄격한 응답 SLA를 보장하지 않습니다.
- **처리 절차**: 제보 접수 후 며칠 이내에 접수 확인 통지를 발행하며, 이후 검증을 거쳐 보안 패치 배포 또는 설계 결정 사항을 문서화하여 공유합니다.
- **에스컬레이션 기준**: 비공개 제보 후 2주 동안 아무런 회신이 없는 경우, 세부 공격 벡터를 노출하지 않고 *"unacknowledged private report, see Security tab"*이라는 내용의 공개 Issue를 등록하여 진행을 요청할 수 있으며, 이는 정상적인 에스컬레이션 절차로 인정됩니다.

---

## 3. Mimir 및 Muninn — 실질 공격 표면 및 핵심 보안 통제

Mimir와 Muninn은 모두 **OPC UA 클라이언트**로 동작합니다.
서버의 노드 구조를 브라우징(Browse)하거나 메트릭을 샘플링(Sample)하여 동작을 수행하므로, 악의적으로 조작되었거나 침해된 OPC UA 서버의 응답은 제어할 수 없는 외부 입력으로 간주됩니다. 또한 두 컴포넌트 모두 거버넌스 레지스트리로부터 JSON 사양 문서를 파싱합니다.

### 3.1 Muninn의 2대 핵심 보안 통제 (실질적 침투 평가 대상)
Muninn은 엣지 송출 단계에서 2가지 실질적인 보안 통제를 직접 집행하며, 이 통제의 무력화 여부가 유효한 보안 결함(Finding)의 핵심 평가 기준입니다:

1. **출처 검증 (Provenance Verification)**:
   - 로컬에 미러링된 거버넌스 레지스트리의 원시 바이트(raw bytes)로 SHA-256 체크섬을 직접 다시 계산하고, 같은 디렉터리의 `manifest.json` 해시와 1:1로 대조합니다.
   - **체크섬이 일치하지 않으면 노드 출생(NBIRTH)을 발행하지 않고 기동을 중단합니다.**
   - 검증한 바이트와 실제 발행되는 정의가 달라지게 하거나(검증은 A로 통과하고 출생은 B로 발행), 무결성 검증을 우회해 정의를 출생시킬 수 있는 경로는 중대한 보안 결함으로 평가합니다.
   - Bifrost의 발행자 증명 `manifest.dsse.json`이 있으면 `identity/authorized-keys.jsonl`에 등록된 그 발행자의 키로 서명을 검증하고, 서명 대상이 실제로 읽은 두 파일인지 확인합니다. 또한 `identity/activation-policy.json`이 그 발행자에게 매니페스트의 kind와 ref에서 대상 `recipe-publication`의 `publish` 권한을 여전히 부여하는지와 정책의 `default`가 `"deny"`인지도 확인합니다(정책 파일이 없으면 권한이 없는 것으로 봅니다). 검증에 실패하면 기동을 중단하며, 기본으로 `manifest.dsse.json`이 없는 미서명 레시피 발행물을 거부합니다. `--allow-unsigned-recipe`를 지정하면 해시 확인만으로 미서명 레시피를 허용하며, 이 플래그는 레시피 요건만 풉니다. `--require-attestation`은 계속 받아들이지만 단독으로는 동작을 바꾸지 않습니다. 증명이 검증되지 않는 서명 발행물, 발행자에게 `publish` 권한이 없는 서명 발행물, 또는 `--allow-unsigned-recipe`를 지정하지 않은 상태의 미서명 레시피를 Muninn이 birth할 수 있는 경로는 유효한 보안 결함으로 인정합니다.
   - Muninn `--hierarchy`는 매핑 릴리스의 해시 체인을 확인한 뒤 승인 증명(`attestations/<approvalId>.dsse.json`)과 head 증명(`head-attestations/<stream>.dsse.json`)이 있으면 레지스트리 루트의 `identity/authorized-keys.jsonl`과 `identity/activation-policy.json`에서 서로 다른 두 등록 키, 서명 대상, `mapping-publication`과 `mapping-release`의 `publish`·`approve` 권한, 만료 시각을 검증합니다. 기본으로 승인 증명이나 head 증명이 빠진 계층 릴리스를 거부합니다. `--allow-unsigned-hierarchy`를 지정하면 릴리스 해시 체인만으로 미서명 계층을 허용하며, 이 플래그는 계층 요건만 풉니다. `--hierarchy-floor`를 지정하면 기록된 최고 head 버전과 해시도 대조합니다. 승인 증명이나 head 증명이 있는데도 검증에 실패한 계층, head 서명자에게 정책 권한이 없는 계층, 만료된 head, `--allow-unsigned-hierarchy`를 지정하지 않은 상태의 미서명 head, 또는 `--hierarchy-floor`에 기록된 것보다 낮은 head 버전으로 Muninn이 birth하는 경로는 유효한 보안 결함으로 인정합니다.

2. **송출 유효성 검증 (Egress Validation)**:
   - 실시간으로 수집되는 모든 센서 샘플을 기 출생된 거버넌스 계약 정의와 엄격히 대조 검증합니다.
   - **계약 규격을 위반하거나 미승인된 메트릭은 즉시 폐기(Drop)하여 버스 유입을 원천 차단합니다.**
   - 이 유효성 검증을 우회하여 거버넌스 정의와 일치하지 않는 비적격 메트릭을 Sparkplug NDATA 버스로 방출할 수 있는 경로는 유효한 보안 결함으로 평가됩니다.

### 3.2 Mimir의 거버넌스 승인 경계
Mimir는 오직 정의의 **제안(Propose)**만을 수행하도록 격리되어 있습니다:
- Mimir가 OPC UA 주소 공간을 브라우징하여 생성한 파생 정의는 Bifrost의 호환성 게이트(Gate)가 이를 검증하고 정식 승인하기 전까지는 절대로 표준/정본(Canonical) 거버넌스 계약이 될 수 없습니다.
- Bifrost의 게이트 검증을 거치지 않고 Mimir의 출력이 거버넌스 정본으로 승격되거나 시스템에 직접 주입되는 경로가 존재한다면 유효한 보안 결함으로 평가됩니다.

### 3.3 서비스 거부(DoS) 공격 벡터
위 통제 외에도, 악의적으로 조작된 OPC UA 서버 응답, 비정상적인 레지스트리 문서, 또는 위조된 Sparkplug 페이로드 주입을 통해 프로세스 충돌(Crash), 무한 루프/행(Hang), 메모리 고갈을 유발하는 벡터는 취약점 검토 대상입니다.

### 3.4 레지스트리 소비자별 검증 범위

Bifrost 레지스트리의 레시피 발행물이나 매핑 릴리스를 읽는 구성 요소는 저마다 확인하는 항목이 달라 소비자별로 "승인된 정의"의 뜻이 다르며, 아래 표에 각 소비자의 검증 범위를 정리합니다.

| 소비자 | 확인하는 것 | 확인하지 않는 것 |
| --- | --- | --- |
| Heimdall (Bifrost) | 활성화 원장에 적힌 버전만 바인딩합니다. 기준 파일, `manifest.json`, `manifest.dsse.json`의 해시가 원장 항목과 일치해야 하며, 증명이 있으면 그 서명과 발행자의 현재 `publish` 권한까지 확인합니다. `REQUIRE_SIGNED_ACTIVATION`은 기본값으로 켜져 있으며(`false`/`off`/`0`으로 끌 수 있음), Heimdall이 거버넌스 활성화를 바인딩할 때 서명이 없거나 손상된 원장, 또는 미서명 발행물이면 폐쇄형 실패로 바인딩을 거부합니다. `REQUIRE_SIGNED_COMMAND` 역시 기본값으로 켜져 있으며(`false`/`off`/`0`으로 끌 수 있음), 읽기에는 적용되지 않지만 레지스트리의 `identity/authorized-keys.jsonl`에 등록된 키로 서명이 검증되지 않거나 규칙의 주체가 일치하지 않는 NCMD 쓰기 명령은 모두 거부합니다. | 샘플 값(Heimdall은 명령을 적용할 뿐 샘플을 발행하지 않습니다). |
| Muninn | 기준 해시와 `manifest.json`의 일치 여부를 확인합니다. 발행자 증명이 있으면 등록된 발행자 키, 서명 대상, kind, ref, version, git commit을 검증하고 `identity/activation-policy.json`(`default`는 `"deny"`)에서 그 발행자의 `publish` 권한을 확인하며, 기본으로 미서명 레시피 발행물과 `--hierarchy`에서 증명이 빠진 계층 릴리스를 거부하며, `--allow-unsigned-recipe`를 지정하면 해시 확인만으로 미서명 레시피를, `--allow-unsigned-hierarchy`를 지정하면 릴리스 해시 체인만으로 미서명 계층을 각각 허용합니다. `--hierarchy`에서는 매핑 릴리스의 승인 증명과 head 증명(두 서명자, 정책 권한, 만료 시각)을 검증하고, `--hierarchy-floor`를 지정하면 이전에 신뢰한 것보다 낮은 head 버전을 거부합니다. 샘플은 멤버 이름과 타입으로 확인합니다. | 활성화된 버전인지 여부(Bifrost는 UDT 정의를 활성화하지 않습니다), 레시피·UDT 버전이 이전 버전으로 되돌아가는지 여부(계층 head는 `--hierarchy-floor`를 지정한 경우에만 확인합니다), 엔지니어링 범위. 샘플 품질은 하위 소비자가 판단하도록 `Quality`와 `ua_statuscode`로 전달합니다. |
| hermod | 조정(reconciliation)을 실행하기 전에 기준 해시가 `manifest.json`과 일치하는지 확인합니다(해시가 없거나 다르면 실행을 거부합니다). `manifest.dsse.json`이 있으면 기동 시 한 번 읽어 레지스트리의 `identity/authorized-keys.jsonl`에 등록된 발행자 키 서명, 서명 대상(기준 파일과 `manifest.json`), 매니페스트의 종류·참조·버전과 Git 커밋, `identity/activation-policy.json`의 `publish` 권한을 자체 검증하고, 실패하면 부작용 전에 409 `canonical-attestation-refused`와 `reason`으로 거부합니다. `HERMOD_REQUIRE_ATTESTATION`이 설정되지 않았거나 비어 있으면 켜진 것으로 보고 증명이 없는 발행물도 같은 방식으로 거부하며(기본 켜짐; `false`, `off`, `0`이면 해시 확인만으로 허용), 증명 여부와 발행자를 로그에 남깁니다. | 활성화 원장(`HERMOD_REQUIRE_ATTESTATION`을 `false`, `off`, `0`으로 설정한 상태에서만 증명 없는 발행물을 해시 확인만으로 허용합니다). |
| resequence-twin-lab | 기준 해시를 `manifest.json`과 대조해 `setpointStatus.provenance`에 표시하고, 어느 노드를 읽었는지 함께 보고합니다. `manifest.dsse.json`이 있으면 한 번만 읽어 레지스트리의 `identity/authorized-keys.jsonl`에 등록된 발행자 키 서명, 서명 대상(기준 파일과 `manifest.json`), 매니페스트의 종류·참조·버전과 Git 커밋, `identity/activation-policy.json`의 `publish` 권한을 자체 검증해 `attestation`(`SIGNED`, `UNSIGNED`, `REFUSED`)에 보고하며, `REFUSED`면 `provenance`가 `VERIFIED`라도 탐지 항목을 미검증 상태(`provenanceVerified`가 `false`, `defRef` 없음)로 남깁니다. | 활성화 원장(권고만 하며 현장에는 쓰지 않습니다). |
| Vor | 서로 다른 신뢰 키 둘로 서명된 매핑 스트림 head를 검증하고, 이전에 수락한 최고 버전보다 오래된 head(`head-rollback`)와 만료된 head를 거부합니다. 샘플마다 매핑 정책에 따라 품질, 단위, 타임스탬프 최신성과 시차(skew)를 확인합니다. | Bifrost 레시피 발행물(Vor는 Bifrost 매핑 릴리스를 읽습니다). |

해시 일치만으로 충분한 경우는 레지스트리 디렉터리에 쓸 수 있는 사람을 모두 신뢰할 수 있을 때뿐이며, 그렇지 않다면 발행자 증명이나 활성화 원장을 요구해야 합니다.

---

## 4. 설계상 의도된 기지의 제약 사항 (Known by Design)

다음 항목들은 시스템 아키텍처의 설계 의도에 따른 기본 상태이므로 보안 취약점으로 분류되지 않습니다:

- **검증용 단일 노드 스케일 (Demo Scale)**: 단일 브로커, 단일 엣지 노드, 로컬호스트(localhost) 환경을 전제로 구성되었습니다. 우회할 엔터프라이즈급 강화 배포 태세(Hardened Deployment Posture)가 본래 존재하지 않습니다.
- **전송 계층 보안(TLS) 미적용**: 브로커 인증 자격 증명 및 TLS 암호화 구성은 로컬 하네스 환경의 설정 문제입니다. "데모가 TLS 없이 MQTT에 연결됨"은 테스트 설정일 뿐 시스템 취약점이 아닙니다.
- **컴포넌트 간 상호 인증 부재**: 각 컴포넌트는 공유 코드 없는(Zero-Shared-Code) 공개 데이터 계약 및 유선 사양을 통해 합성되며, 와이어 계약 자체는 주체 신원(Identity)을 운반하지 않습니다. 신원 관리는 Bifrost의 활성화 원장에 집중되며, 관련 한계와 위협 모델은 [bifrost/docs/ENTERPRISE.md §6](https://github.com/yggdrasil-iiot/bifrost/blob/main/docs/ENTERPRISE.md)에 상세히 기술되어 있습니다.
- **표준 정렬 vs 인증**: ISA-95 및 AAS 모델과의 부합성은 개념적 정렬(Alignment)을 의미하며, 공인 기관의 보안 또는 적합성 인증(Certification)을 의미하지 않습니다.

---

## 5. 보안 평가 제외 대상 (Out of Scope)

다음 항목에 대한 제보는 처리 범위에서 제외됩니다:

- **실제 악용 경로가 없는 서드파티 라이브러리 취약점**: 본 프로젝트의 코드를 통해 도달 가능한 실행 경로(Exploit Path)가 입증되지 않은 단순 의존성 CVE는 해당 업스트림 프로젝트로 제보해야 합니다. (Mimir: Eclipse Milo, Jackson / Muninn: Eclipse Tahu, Eclipse Paho, Logback 등)
- **로컬 파일시스템 쓰기 권한 전제 공격**: 거버넌스 레지스트리 저장소나 호스트 머신의 파일시스템에 대한 직접적인 쓰기/수정 권한을 전제로 하는 공격 시나리오.
- **Bifrost의 `sim` 모듈**: 단위 및 시뮬레이션 검증을 위해 격리된 테스트 픽스처(Test Fixture) 코드.

---

## 6. 보안 패치 지원 버전

현재 본 프로젝트는 1.0 정식 릴리스 이전 단계(Pre-1.0)에 있습니다.
보안 패치 및 유지보수는 오직 **각 저장소의 기본 브랜치(Default Branch: `main` 또는 `master`)**와 태그가 존재하는 경우 **최신 릴리스 태그**에 대해서만 제공됩니다.
