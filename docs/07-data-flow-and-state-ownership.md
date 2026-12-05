# 07 — Data Flow, State Ownership & Persistence

> **신규 보충 참고 지식.** 주제별 상태는 서로 다르다: **Data Flow [미학습]**, **State Ownership [진행 중]**, **Persistence와 Lifecycle [진행 중]**. 상세 근거는 [학습 대장](10-learning-evidence-and-open-questions.md).
> 선행: [Boundary & Collaboration](06-system-boundary-and-collaboration.md) → 후속: [Reliability](05-use-case-flows-and-reliability.md), [Decisions](08-decisions-tradeoffs-and-quality.md).

## 1. Data Flow — 데이터 하나를 끝까지 추적한다

**정의:** 요청/이벤트/데이터가 생성되어 시스템 경계를 넘고, 변환·검증·저장·소비·출력되는 경로.

**목적:** "API가 동작한다"는 주장 대신, 실제 데이터가 어디에서 어떤 책임으로 변형·보존되는지 설명한다.

```text
Input → Boundary / Contract → Validation
      → Transformation → Persistence
      → Consumer / Query → Output
```

### 공개용 합성 예시 — 사용자의 표시 이름 변경

```text
사용자 요청(name = "Mina")
   ↓ HTTP 요청 스키마
입력 검증 (길이·권한)
   ↓
도메인 규칙 적용 (표시명 형식)
   ↓
사용자 상태 저장 (DB)
   ↓
갱신 결과 조회/응답
```

각 연결마다 **Input → Transform → Output → Owner → Failure → Evidence**를 확인한다. "어떤 필드가 버려졌는지", "검증 실패 후 영속 상태가 변경됐는지", "DB 행을 실제로 읽어봤는지"가 핵심이다.

기존 [04 — Engineering Done](04-engineering-done.md)은 Observe/Trace/Validate의 실행 체크를, [02 — System Thinking](02-system-thinking.md)은 Zoom level을 이미 다루므로 여기서는 반복하지 않는다.

## 2. State Ownership — 누가 무엇에 대해 권위가 있는가?

**정의:** 특정 사실의 권위 있는 기록을 유지하고 정정하는 주체와, 이를 소비하는 사본·캐시·UI Projection을 구분하는 것.

- 클라이언트 화면의 `isPaid`는 실제 청구의 증거가 아닐 수 있다.
- 외부 결제사가 실제 승인 상태의 권위자일 수 있고, 로컬 주문 DB가 **의도한 주문 조건**의 권위자일 수 있다. "진실의 원천"은 **무슨 사실인가**에 따라 달라진다.
- `UNKNOWN`은 확인 부족, `MISMATCH`는 관찰된 불일치다. 기존 [05](05-use-case-flows-and-reliability.md)에서 Q&A와 사례를 보존한다.

## 3. State Lifecycle — 상태를 '값'이 아니라 '규칙'으로 정의한다

상태 모델링은 단순 enum 나열이 아니라 전이의 **Trigger / Guard / Action / Invariant**를 명시하는 일이다.

```text
DRAFT → SUBMITTED → PROCESSING → SUCCEEDED
                           ↘ FAILED
                           ↘ REVIEW_REQUIRED
```

위 상태는 합성 예시다. 실제 도메인마다 허용 전이·재시도·최종 상태가 달라진다.

검토 항목:
- 무엇이 전이를 시작하는가? 누구에게 변경 권한이 있는가?
- 어떤 조건에서 전이를 허용/거절하는가?
- API 성공 응답보다 강한 성공 후 조건은 무엇인가?
- 트랜잭션 내부 변경과 외부 시스템 반영 사이의 간극은 어떻게 복구하는가?
- 영속 저장·캐시·메시지/이벤트·사용자 화면 중 무엇이 상태 원본인가?

## 4. Persistence / Consistency — 보충 참고

**Persistence:** 프로세스가 종료되어도 필요한 상태가 남도록 하는 저장 책임. **Consistency:** 정의한 제약과 외부 상태의 정합성을 만족시키려는 목표. 저장 성공, 외부 작업 성공, 사용자 응답 성공은 서로 독립적으로 실패할 수 있다.

- DB의 트랜잭션 원자성과 외부 API의 효과를 혼동하지 않는다.
- **동일한 논리적 요청의 멱등성**과 **동일 주문의 중복 청구 금지**는 다른 보장이다.
- 자세한 ACID/MVCC/JPA 1차 캐시 Q&A 기록은 [05의 심화 참고](05-use-case-flows-and-reliability.md)에 남겨두고 이 문서에서 중복 강의하지 않는다.

## 면접에서 확인할 질문

> "API 응답이 유실됐는데 외부 작업은 성공할 수 있다. 어느 상태를 조회하고, 어떤 보장을 근거로 사용자에게 성공이라고 말하는가?"

## 학습 검증의 경계

- State Ownership·PG 조회·불일치 분리는 질문과 답변이 있었지만 **일반화된 상태 전이 모델의 독립 작성은 확인되지 않았다**.
- Data Flow 전체 추적은 기존 문서에 방법이 기록되어 있지만, 해당 학습 교시의 독립 설명 검증은 확인되지 않았다.
