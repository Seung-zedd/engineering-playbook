# 08 — Decision, Trade-off & Quality Constraints

> **신규 보충 참고 지식 · 세부 학습 상태 별도 관리.** [학습 대장](10-learning-evidence-and-open-questions.md) 참조.
> 선행: [Boundary](06-system-boundary-and-collaboration.md), [Flow/State](07-data-flow-and-state-ownership.md) → 후속: [Observe/Validate](04-engineering-done.md), [면접 매핑](09-on-demand-interview-mapping.md).

## 1. Decision은 '선택'뿐 아니라 '근거'를 남긴다

**정의:** 복수의 설계 대안 중 하나를 고를 때 요구사항·제약·검증 증거·손해 보는 점을 명시하는 행위.

```text
Problem / Required Guarantee
   → Constraints & Assumptions
   → Alternatives
   → Evaluation Criteria
   → Decision & Trade-off
   → Evidence / Revisit Trigger
```

**왜 필요한가?** "무슨 기술을 사용했나"보다 "왜 이 조건에서 그 대안이 더 적합했나"를 설명하려는 목적이다.

### 공개용 합성 예시: 진행 상태 표시 방식

| 후보 | 이점 | 비용·제약 |
| --- | --- | --- |
| Polling | HTTP 기반 구현·복구가 비교적 단순 | 반복 조회 비용, 갱신 간격 |
| SSE | 서버→클라이언트 단방향 상태 변경을 빠르게 통지 | 연결 수·재연결·이벤트 누락·프록시 고려 |
| WebSocket | 양방향 이벤트에 유용 | 연결과 상태 관리 복잡도 |

선택은 요구된 지연, 연결 수, 양방향 필요성, 오류 복구 조건을 확인한 뒤 결정한다. **SSE는 상태의 영속 원본이 아니다.** 자세한 장애 예시는 [05](05-use-case-flows-and-reliability.md)에 있다.

## 2. Config / Policy / Invariant / Constant를 구분한다

| 구분 | 질문 | 합성 예시 |
| --- | --- | --- |
| Domain Invariant | 깨지면 안 되는 비즈니스 규칙은? | 확정된 주문에 중복 청구 금지 |
| Configurable Policy | 운영 중 또는 배포 환경에 따라 조정하는가? | 최대 조회 횟수, 백오프 상한 |
| Fixed Constant | 의미가 고정되고 변경 이유가 드문가? | 프로토콜 버전 상수 |
| Decision Record | 왜 이 값·저장 위치·인터페이스를 선택했는가? | 예상 부하 및 관측 비용에 따른 선택 |

설정값을 모두 환경변수로 옮기는 것 자체가 목적은 아니다. **변경 주체, 범위, 검증, 기본값의 근거, 롤백**을 먼저 묻는다.

기존 학습 기록에서 Config 하드코딩 문제는 **언급된 사례만 확인되며 이 교시의 이해 검증은 불충분**하므로 [확인 필요]로 유지한다.

## 3. NFR / Quality Attribute — 신규 보충

**정의:** 기능을 *어떤 품질과 제약 아래* 제공해야 하는지에 관한 요구. 기능(FR)이 존재한다고 해서 자동으로 품질이 보장되지 않는다.

좁은 범위에서 우선 검토할 항목:
- **Correctness / Integrity:** 잘못된 상태 변경·중복 효과 방지
- **Availability / Recoverability:** 일시적 장애 중 사용자와 데이터의 안전
- **Latency / Throughput:** 허용 응답 지연과 처리량 (실제 목표값 확인 필요)
- **Observability:** 이상을 감지하고 원인·실제 상태를 확인할 수 있는가
- **Security / Privacy:** 권한·민감정보·경계 침범 방지

실제 수치를 알지 못하면 SLO나 성능 달성치를 지어내지 않는다. 요구사항 및 측정 근거가 있을 때만 기록한다.

## 4. Decision Record (간단 템플릿)

```text
Context / Problem:
Required Outcome & Invariants:
Known Constraints / Unknowns:
Options (A/B):
Decision & Why:
What We Give Up:
How To Observe / Validate:
Known Limitation:
Revisit When:
```

**면접 검증 질문:** "같은 기능을 Polling이 아닌 SSE로 구현했다면, 어느 조건에서 의사결정이 뒤집히는가? 그 근거를 무엇으로 측정했는가?"

**학습 주의:** 이 템플릿은 작성 참고 자료일 뿐, 사용자가 실제로 모든 대안 비교·성능 측정을 완료했다고 의미하지 않는다.
