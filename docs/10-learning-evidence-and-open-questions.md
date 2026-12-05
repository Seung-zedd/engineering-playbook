# 10 — Learning Evidence & Open Questions

> **학습 이력 감사표 (2026-12-05 기준)** · 공개 가능한 일반 개념만 기록한다. 개인정보·사내 구현 정보·기업별 면접 복기는 보관하지 않는다.
> **Knowledge Documentation ≠ Knowledge Acquisition.** 문서에 쓰여 있다는 이유로 학습 완료 처리하지 않는다.

## 판정 기준

- **[완료]** 확인 가능한 대화에서 학습자가 질문에 답하고 개념의 차이를 스스로 설명했으며, 해당 **좁은 범위**에서 이해를 검증함.
- **[진행 중]** Q&A 또는 설명이 있었지만 일반화·반례·설계 작성 등 독립 검증이 남음.
- **[미학습]** 독립적인 교시/Q&A를 아직 진행하지 않았음. 문서·목차상의 소개는 학습으로 간주하지 않음.
- **[확인 필요]** 과거 언급·문서만으로 본인의 실제 학습/설명 수준을 확정하기 어려움.

**주의:** 이 상태는 `Engineering Playbook`의 **학습 검증 상태**다. 구현 성공, 직무 경력, 면접 준비 저장소의 점수·레벨과 일치하지 않는다.

## 확인된 학습 근거 — 범위별

| 주제 | 판정 | 이 대화에서 확인된 근거 및 남은 검증 |
| --- | --- | --- |
| Problem / Actor / Goal | **[완료]** | Actor의 문제·목표와 해결 수단을 구분했고, 사용자/운영자/이해관계자의 관점을 질문·답변으로 검토함. 특정 제품에 대한 일반화는 별도 검증 대상. |
| Use Case Black Box / Precondition / Result | **[완료]** | 내부 알고리즘을 Use Case에서 분리하고, 시작 전제조건 및 Result와 Success Postcondition을 직접 구분해 답함. |
| Success Postcondition / Outcome | **[완료]** | 성공 메시지가 있어도 영속 상태가 없으면 Use Case 성공이 아니라는 문제에 답하고 설명함. |
| Main / Alternative / Exception Flow의 기본 구분 | **[완료]** | Goal 미달성과 Exception을 혼동했으나 후속 Q&A에서 차이를 재구성하고 세 흐름이 한 Use Case에 속함을 직접 설명함. **정교한 명세 작성은 별도 항목**. |
| Extension Point / Resumption / Termination 명세 | **[진행 중]** | 검색 장애의 분기 지점을 잘못 잡았다가 수정 설명을 받음. 자신의 새로운 명세를 독립 작성·검증한 근거는 없음. |
| UML `include/extend/generalization` | **[진행 중]** | 선택적 번역에 `extend`를 정확히 선택함. `include`와 Precondition 혼동을 교정받았고, 출처 제공의 Use Case 분리 문제는 미답변. |
| System Boundary | **[미학습]** | 기존 02에 개념 정의가 있으나 본격적인 Boundary 교시와 독립적 경계 설정 Q&A 확인되지 않음. |
| Responsibility / Component Role / Collaboration | **[미학습]** | 개념 설명이 문서에 있으나 책임·협력 명세를 스스로 수행했다는 확인 가능한 Q&A 없음. |
| End-to-end Data Flow / Trace | **[미학습]** | Trace를 해야 한다는 원칙은 문서에 있으나 실제 합성 사례로 흐름을 독립 추적하는 검증은 미실시. |
| State Ownership / 권위 있는 근거 | **[진행 중]** | Client의 인식과 서버/PG의 실제 상태 차이, 상태 조회, PG–Local 금액 불일치에 대해 질문·설명함. 일반 도메인 상태 소유권 설계는 검증 전. |
| State Lifecycle / Persistence | **[진행 중]** | PROCESSING/SUCCEEDED/UNKNOWN 및 JPA·DB 상태 Q&A 수행. 독립적인 전이표/상태 모델 작성은 미확인. |
| Invariant / 중복 효과 방지 | **[진행 중]** | Postcondition과 불변조건의 차이를 논의하고 요청 단위 멱등성과 주문 단위 불변조건을 질문함. 동시성·외부 거래 장애 전 범위 독립 검증 없음. |
| HTTP Stateless / SSE / PRG | **[진행 중]** | Stateless 의미를 스스로 정정하고 SSE·PRG를 장애 복구에 연결함. 경합·재연결 조건 포함 설계 검증은 아직 없음. |
| Transaction / ACID / MVCC / JPA 1차 캐시 | **[진행 중]** | UNIQUE·롤백·READ COMMITTED·REPEATABLE READ·벌크 UPDATE 문제 Q&A 진행. 격리 수준 전체나 동시 실행 검증으로 일반화하지 않음. |
| Retry / Idempotency / PG Reconciliation | **[진행 중]** | 멱등성 키의 범위를 질문하고 PG 조회·금액 검증·불일치 분리·지수 백오프를 제안함. Production-grade 보장과 예외 경로 증거는 검증 전. |
| Decision / Config / Constants | **[확인 필요]** | 변경 가능한 설정값과 하드코딩 문제를 언급한 이력이 있으나 설계 대안·검증 범위를 확인하는 독립 Q&A 부족. |
| Trade-off / NFR / Quality Constraints | **[미학습]** | 비교 틀은 신규 참고 문서 08에 있지만 품질 목표와 대안을 근거로 설명하는 교시 미진행. |
| Observation / Validation / Evidence / DoD | **[진행 중]** | TEST PASS가 실제 완료를 보장하지 않는다는 원칙과 PG 실상태 검증의 필요성을 토론함. 새로운 시스템에서 실제 evidence를 수집·설명하는 검증은 미완료. |
| Unknown Unknowns / Retrospective | **[확인 필요]** | 기존 03에 질문 발견 루프가 기록되어 있으나 해당 절의 독립적인 이해도 검증은 확인되지 않음. |
| Limitations / Implemented vs Proposed | **[확인 필요]** | 04에 한계 분류 원칙이 있으나 전체 설계의 한계를 스스로 분리한 설명 검증은 불충분. |

> [완료]는 **좁은 개념의 재설명 확인**이다. 해당 기능을 실제 구현했다거나 면접에서 항상 설명할 수 있음을 뜻하지 않는다.

## 답변이 남아 있는 질문과 후속 작업

### Q1 — 최우선: 출처 제공과 `«include»` (미답변)

> 관광 정보 검색 시 답변과 출처를 반드시 함께 제공해야 한다면, 출처 제공은 별도의 `«include»` Use Case인가? 아니면 검색 Use Case 내부의 필수 성공 조건인가?

- 최초 출처: [05 — Use Case 간 관계의 미해결 질문](05-use-case-flows-and-reliability.md).
- 검증 포인트: 필수 수행 여부 **뿐 아니라** 독립적인 Actor-System 목표/상호작용 여부.
- **정답 미기록:** 학습자가 다음 Q&A에서 먼저 판단한다.

### Q2 — Extension Flow 명세 독립 작성 (미완료)

합성 검색/로그인 Use Case에서 Extension Point, Condition, Flow, Resumption/Termination 및 Postcondition을 학습자가 직접 작성해 검증한다. 과거에는 분기 지점 판단을 교정받음.

### Q3 — 외부 거래 성공 / 로컬 DB 미반영 (부분 답변 · 추가 검증 필요)

원래 [05의 과거 미해결 문제](05-use-case-flows-and-reliability.md): "외부 거래는 성공했지만 서버 종료로 로컬 상태만 PROCESSING인 경우 어디에서 어떻게 확인/복구하는가?"

**후속 Q&A에서 확인:** 외부 거래 조회 API를 관찰 근거로 삼고, 로컬 주문의 식별자·금액·통화·상태를 비교한 뒤 일치 여부에 따라 동기화/조사를 구분함. `UNKNOWN`과 `MISMATCH`를 별도로 다루고, 조회 재시도에 지수 백오프를 고려함.

**남은 검증:** 복구 중 중복 요청·동시성 제어, 외부 거래 ID 보존 및 정확한 최종 상태, 안전한 자동 조정의 경계, 실행 Evidence. 따라서 **완전 해결로 표시하지 않음**.

### Q4 — 시스템 경계부터 데이터 흐름까지 (미학습)

합성 Use Case를 하나 골라 Boundary → Responsibility → Role → Collaboration → Flow → State Ownership을 사용자가 독립적으로 설명할 수 있는지 Q&A로 검증한다. 정답 작성 전까지 미학습으로 유지한다.

## 출처·보안·갱신 규칙

- **근거 범위:** 이 프로젝트의 확인 가능한 학습 대화(직접적인 사용자 답변/오개념 교정), 실제 공개 저장소의 기존 `README.md` 및 `docs/01~05`.
- 본 문서의 상태는 특정 시점의 **관찰 기록**으로, 이후 다른 대화·면접 저장소에서 학습했을 가능성을 부정하지 않는다. 확인 못 한 것은 **[확인 필요]**로 둔다.
- 상태 변경 시 `개념 / 원래 상태 → 변경 상태 / 직접 설명한 핵심 내용 / 반례 또는 근거 / 남은 문제`를 함께 기록한다.
- 새로운 참고 문서를 추가하는 행위만으로 학습 상태를 올리지 않는다.
- 회사 비공개 코드·API·인프라·고객·업무상 결과물은 공개하지 않는다. 불확실할 경우 구체 정보를 제거하거나 공개를 보류한다.
