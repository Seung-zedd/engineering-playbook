# Engineering Playbook

실전 소프트웨어 개발과 Agentic Coding 과정에서 얻은 재사용 가능한 엔지니어링 원칙을 기록한다.

이 저장소는 특정 프레임워크의 사용법보다 **문제를 이해하고, 시스템을 설계하고, 실제 상태를 검증하고, 결과를 책임지는 방법**을 다룬다.

## Core Principle

> **TEST PASS ≠ ENGINEERING DONE.**

Agent가 구현을 완료한 순간은 작업의 끝이 아니다. Human의 검증이 시작되는 순간이다.

> **Understand the forest. Verify the trees.**
>
> **If I cannot explain it, I do not own it yet.**

## 이 저장소를 읽는 법

**Top-down Knowledge Mapping + On-demand Deep Learning**

1. 먼저 문제의 전체 구조를 지도에서 찾아본다. 전체를 암기하거나 처음부터 모든 단원을 수강할 필요는 없다.
2. 실제 시스템 설계 질문에서 필요한 Lens만 선택하고 연결된 문서를 읽는다.
3. 이해되지 않는 지점만 한 교시씩 질문·반례·설명 검증을 한다.
4. **문서의 존재 ≠ 학습 완료.** 학습 상태는 직접 설명한 근거가 있을 때만 변경한다.

[학습 근거와 남은 문제](docs/10-learning-evidence-and-open-questions.md) · [면접 질문 연동법](docs/09-on-demand-interview-mapping.md) · [기존 Engineering Done 체크리스트](docs/04-engineering-done.md)

### System Architecture Lens

```text
Problem → Goal → Use Case
       → Boundary → Responsibility → Role → Collaboration
       → Data Flow → State Ownership
       → Postcondition / Invariant
       → Decision & Trade-off
       → Observation → Validation → Evidence → Limitation
```

이는 **분석 렌즈의 연결 순서**이지 모든 면접 질문에 모든 단계를 의무적으로 적용하는 체크리스트가 아니다. 필요한 지점에서 확대(Zoom In)하고 다시 시스템 전체로 복귀(Zoom Out)한다.

### 상태 표기와 증거 기준

- **[완료]:** 이 대화에서 개념을 자신의 말로 설명한 Q&A 근거가 확인됨. 해당 개념의 **검증된 좁은 범위**만 의미한다.
- **[진행 중]:** 대화나 연습은 했지만 독립적인 설명·설계·반례 검증이 남음.
- **[미학습]:** 교시 또는 독립 Q&A를 아직 진행하지 않음. 참고 문서만 있을 수 있음.
- **[확인 필요]:** 문서·과거 언급만으로 실제 학습 정도를 확정할 수 없음.

**학습 상태 ≠ 구현 경험 ≠ 면접 준비 상태.** 학습 상태의 판단 근거와 미해결 문제는 [10번 대장](docs/10-learning-evidence-and-open-questions.md)에 적는다. 아래 새 문서 06~09는 **신규 보충 참고 지식**이며 학습 이력으로 계산하지 않는다.

## Top-down Knowledge Map

각 행은 **왜 필요한가 / 어디서 읽는가 / 무엇을 먼저 알고 다음으로 연결하는가 / 면접에서 무엇을 질문받는가 / 학습 상태**를 나타낸다.

### A. Product & Use Case — 무엇을 위해 존재하는가?

| 주제·핵심 개념 | 왜 배우는가 | 문서 | 선행 → 후속 | 면접 핵심 질문 | 상태 |
| --- | --- | --- | --- | --- | --- |
| Problem / Actor / Goal — 문제와 목표 구분 | 구현 수단보다 사용자 목적을 먼저 정의 | [02](docs/02-system-thinking.md) | 시작 → Use Case | 누구의 어떤 문제를 푸는 시스템인가? | **[완료]** |
| Use Case / Black Box / Precondition / Result | Actor-System 계약을 구현 세부와 분리 | [02](docs/02-system-thinking.md) | Goal → Flow | 성공 메시지와 실제 성공을 어떻게 구분하나? | **[완료]** |
| Main / Alternative / Exception Flow — 기본 구분 | Goal 미달성과 예외 발생을 혼동하지 않음 | [05](docs/05-use-case-flows-and-reliability.md) | Use Case → 명세 작성 | 결과 0건은 항상 시스템 오류인가? | **[완료]** |
| Extension Point / Resumption / Termination | 분기 조건·복귀·종료를 검증 가능한 명세로 표현 | [05](docs/05-use-case-flows-and-reliability.md) | Flow → UML / Boundary | 장애 분기는 몇 단계에서 시작하고 어디로 복귀하나? | **[진행 중]** |
| UML `«include»` / `«extend»` / Generalization | 필수 재사용·선택적 확장·특수화를 구분 | [05](docs/05-use-case-flows-and-reliability.md) | Use Case → Boundary | 필수 출처 제공은 별도 `include`인가? | **[진행 중]** |

### B. System Structure & Runtime — 어디서 누가 무엇을 하는가?

| 주제·핵심 개념 | 왜 배우는가 | 문서 | 선행 → 후속 | 면접 핵심 질문 | 상태 |
| --- | --- | --- | --- | --- | --- |
| System Boundary / External Contract | 시스템의 책임 시작·종료와 외부 의존성 확인 | [02](docs/02-system-thinking.md), [06](docs/06-system-boundary-and-collaboration.md) | Use Case → Responsibility | 우리 시스템이 보장할 결과는 어디까지인가? | **[미학습]** |
| Responsibility / Role / Collaboration | 객체·컴포넌트 책임 분리와 협력 구조 설명 | [06](docs/06-system-boundary-and-collaboration.md) | Boundary → Flow | 이 책임을 왜 이 컴포넌트에 배정했나? | **[미학습]** |
| Data Flow / Transformation / Trace | 입력부터 저장과 소비까지 실제 데이터 경로 검증 | [07](docs/07-data-flow-and-state-ownership.md), [04](docs/04-engineering-done.md) | Collaboration → State | 이 입력 필드는 어디서 만들어져 어디로 이동하나? | **[미학습]** |
| State Ownership / Authoritative Record | 클라이언트·DB·외부 서비스 중 사실의 권위 구분 | [07](docs/07-data-flow-and-state-ownership.md), [05](docs/05-use-case-flows-and-reliability.md) | Flow → Persistence | 클라이언트와 외부 거래 상태가 다르면 무엇을 조회하나? | **[진행 중]** |
| State Lifecycle / Persistence | 상태 전이 조건과 장애 이후 보존 책임 이해 | [07](docs/07-data-flow-and-state-ownership.md) | State Owner → Invariant | PROCESSING에서 SUCCEEDED로 언제 이동할 수 있나? | **[진행 중]** |

### C. Guarantees & Decisions — 무엇을 보장하고 왜 그렇게 설계하는가?

| 주제·핵심 개념 | 왜 배우는가 | 문서 | 선행 → 후속 | 면접 핵심 질문 | 상태 |
| --- | --- | --- | --- | --- | --- |
| Success Postcondition / Result | 응답과 보장된 결과 상태 분리 | [02](docs/02-system-thinking.md), [05](docs/05-use-case-flows-and-reliability.md) | Goal → Invariant | HTTP 성공 응답만으로 Goal 성공을 증명할 수 있나? | **[완료]** |
| Invariant / Request-level Idempotency | 같은 논리적 요청의 중복 효과 방지 | [05](docs/05-use-case-flows-and-reliability.md) | Postcondition → Recovery | 같은 키 재시도와 같은 주문 재결제는 어떻게 다른가? | **[진행 중]** |
| Concurrency / ACID / MVCC / JPA Cache | DB 원자성·격리와 캐시의 서로 다른 보장 이해 | [05](docs/05-use-case-flows-and-reliability.md) | Persistence → Decision | UNIQUE 충돌과 외부 API 실행 간 원자성의 한계는? | **[진행 중]** |
| Retry / Unknown / Mismatch / Recovery | 장애 후 안전하게 실제 결과 확인·대사 | [05](docs/05-use-case-flows-and-reliability.md), [07](docs/07-data-flow-and-state-ownership.md) | Invariant → Evidence | PG 성공·로컬 PROCESSING이면 어떤 순서로 복구하나? | **[진행 중]** |
| HTTP Stateless / PRG / SSE | 전송·알림·조회·영속 상태를 혼동하지 않음 | [05](docs/05-use-case-flows-and-reliability.md), [08](docs/08-decisions-tradeoffs-and-quality.md) | Flow / State → Trade-off | SSE 이벤트 유실 후 어떻게 상태를 복원하나? | **[진행 중]** |
| Decision / Config / Constant / Policy | 변경 가능한 운영 정책과 불변 제약의 책임 분리 | [08](docs/08-decisions-tradeoffs-and-quality.md) | State / Invariant → Trade-off | 기본값을 왜 그 값으로 정했고 누가 변경할 수 있나? | **[확인 필요]** |
| Trade-off / NFR / Quality Attributes | 설계 대안의 비용·품질 제약을 근거로 비교 | [08](docs/08-decisions-tradeoffs-and-quality.md) | Decision → Validation | Polling과 SSE의 선택이 뒤집히는 조건은? | **[미학습]** |

### D. Evidence & Engineering Ownership — 어떻게 검증하고 책임지는가?

| 주제·핵심 개념 | 왜 배우는가 | 문서 | 선행 → 후속 | 면접 핵심 질문 | 상태 |
| --- | --- | --- | --- | --- | --- |
| Observation / Validation / Evidence / DoD | 테스트 통과보다 강한 실측 기반 완료 주장 | [01](docs/01-engineering-mindset.md), [04](docs/04-engineering-done.md) | Decision → Limitation | 실제 데이터·로그·상태 중 무엇으로 동작을 입증했나? | **[진행 중]** |
| Unknown Unknowns / Retrospective | 모르는 질문을 발견하고 Evidence로 전환 | [03](docs/03-unknown-unknowns.md) | Evidence → New Questions | 모르는 점을 어떻게 질문·증거·확인으로 바꾸나? | **[확인 필요]** |
| Limitation / Implemented vs Proposed | PoC 범위와 미구현·가정·한계의 혼동 방지 | [04](docs/04-engineering-done.md), [09](docs/09-on-demand-interview-mapping.md) | Validation → Next Slice | 정확히 무엇을 구현했고 무엇을 아직 입증하지 못했나? | **[확인 필요]** |
| Interview On-demand Mapping | 실제 질문의 필요한 렌즈만 골라 심화 학습 | [09](docs/09-on-demand-interview-mapping.md) | 전체 지도 → 개별 Q&A | 이 질문에 어떤 렌즈가 우선이며 왜 다른 렌즈는 후순위인가? | **[미학습]** |

## Documents

기존 문서 `01~05`는 본문의 정의·반례·검증 범위를 보존한다. 새 문서 `06~09`는 독립적으로 읽는 **미학습 참고 자료**이고 `10`은 학습 이력이다.

- [01 — Engineering Mindset](docs/01-engineering-mindset.md) — TEST PASS의 한계, Agent와 Human의 책임, Seniority
- [02 — System Thinking](docs/02-system-thinking.md) — Problem, Boundary, Responsibility, Role, Collaboration, Data Flow 및 Use Case 기본
- [03 — Unknown Unknowns](docs/03-unknown-unknowns.md) — Question First, Tool Second와 Evidence 기반 탐색
- [04 — Engineering Done](docs/04-engineering-done.md) — Slice Loop, Human Validation, Definition of Done
- [05 — Use Case Flows & Reliable Outcomes](docs/05-use-case-flows-and-reliability.md) — Alternative/Exception Flow, UML 관계, Postcondition, 멱등성, Stateless, PRG, SSE 및 상태 복구
- [06 — Boundary & Collaboration](docs/06-system-boundary-and-collaboration.md) — 신규 참고: 시스템 경계, 컴포넌트 책임, 인터페이스
- [07 — Data Flow & State Ownership](docs/07-data-flow-and-state-ownership.md) — 신규 참고: 데이터 변환·추적, 상태 권위·전이
- [08 — Decisions & Trade-offs](docs/08-decisions-tradeoffs-and-quality.md) — 신규 참고: Config/Policy/Invariant, 설계 대안 및 품질 요구
- [09 — Interview Knowledge Mapping](docs/09-on-demand-interview-mapping.md) — 신규 참고: 면접 질문과 공통 원칙의 연결
- [10 — Learning Evidence & Open Questions](docs/10-learning-evidence-and-open-questions.md) — Q&A 확인 범위, 불확실성, 미해결 질문

## Core Loop

```text
Problem
  ↓
Boundary
  ↓
Understand
  ↓
Decide
  ↓
Implement     ← Agent-assisted
  ↓
Observe
  ↓
Validate
  ↓
Explain
  ↓
Next Slice → Repeat
```

## Repository Boundaries & Publication Rules

- 이 **공개 레포**에는 일반화한 기술 개념과 독립적인 합성 예시만 둔다. 회사 내부 데이터/시스템/설계/소스·자격 증명·식별 가능한 고객 정보와 권리 불명확한 업무상 결과물은 공개하지 않는다.
- **별도 [기술 면접 준비 저장소](https://github.com/Seung-zedd/prep-tech-interview-with-gamification)**는 개별 면접 복기용이다(접근 권한 필요). 공개 플레이북에는 기업별 질문·답변을 복제하지 않는다.
- **Implemented / Learned / Proposed / Hypothesized / Verified**의 구분을 유지한다. 참고 지식이나 설계 예시를 본인 구현 경험으로 서술하지 않는다.
- 문서화 전 점검: [09의 공개 기준](docs/09-on-demand-interview-mapping.md) · 상태 변경 전 점검: [10의 근거 대장](docs/10-learning-evidence-and-open-questions.md).

## One-line Reminders

> **Don't stop at green. Understand why it's green.**

> **Do not trust what you have not observed.**

> **If I cannot explain it, I do not own it yet.**

> **Question first, tool second.**

> **Agent가 구현해도 판단 경험치는 Human이 먹는다.**
