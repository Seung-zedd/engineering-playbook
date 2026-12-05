# 09 — Interview-to-Architecture Knowledge Mapping

> **신규 워크플로 참고 문서 · [미학습]** 프레임워크를 제공하는 문서이며 면접 수행 능력을 검증한 기록이 아니다.
> 다른 저장소의 기업별 질문·답변·평가를 복사하지 않는다.

## 목적과 저장소 경계

- **Engineering Playbook (공개):** 공개 가능한 기술 원칙, 아키텍처 관점, 질문 템플릿, 검증 기준, 학습 근거.
- **[별도 기술 면접 준비 저장소](https://github.com/Seung-zedd/prep-tech-interview-with-gamification) (별도 접근 권한 필요):** 실제 질문 복기, 답변 초안, 발화 시뮬레이션 및 개인 준비 상태.

**학습 진도는 면접 준비 상태가 아니다.** 면접에서 말이 막혔다는 사실만으로 미학습이라고 단정할 수 없고, 이 플레이북 문서가 존재한다는 사실만으로 해당 질문을 설명할 수 있다고 주장할 수도 없다.

## 1. Top-down Knowledge Mapping

새 질문을 만나면 필요한 렌즈만 골라 적용한다. **순서를 기계적으로 모두 답할 필요는 없다.**

```text
Problem → Goal → Use Case → Boundary
       → Responsibility → Role → Collaboration
       → Data Flow → State Ownership
       → Postcondition / Invariant
       → Decision & Trade-off
       → Observation → Validation → Evidence → Limitation
```

| Lens | 시스템 설계 면접에서 먼저 묻는 질문 | 우선 참조 |
| --- | --- | --- |
| Problem / Goal / Use Case | 사용자가 어떤 결과를 얻어야 하는가? | [02](02-system-thinking.md), [05](05-use-case-flows-and-reliability.md) |
| Boundary / Role | 무엇을 우리 시스템이 보장하며 외부에 위임하는가? | [06](06-system-boundary-and-collaboration.md) |
| Flow / State | 데이터가 어디서 오고 어떤 상태가 권위 있는가? | [07](07-data-flow-and-state-ownership.md) |
| Invariant / Reliability | 장애·중복·불확실성에서 무엇을 지킬 것인가? | [05](05-use-case-flows-and-reliability.md) |
| Decision / Quality | 왜 그 대안이며 무엇을 포기했는가? | [08](08-decisions-tradeoffs-and-quality.md) |
| Evidence / Limitation | 어떤 실행 증거로 주장할 수 있고 무엇을 모르는가? | [04](04-engineering-done.md), [03](03-unknown-unknowns.md) |

## 2. On-demand Deep Learning Loop

```text
실제 질문 (면접 저장소)
   → 필요한 Lens 1~3개 선택
   → Playbook에서 기존 지식/미학습/불확실성 확인
   → 질문 하나 선택해 Q&A + 자신의 말로 설명
   → 사례/반례/관측 근거 검증
   → Playbook 학습 근거 대장 업데이트
   → 면접 저장소에서는 해당 Playbook 문서만 링크
```

**한 교시씩 진행:** 사용자가 다음 단계로 이동하겠다고 명시하기 전까지 새로운 단원으로 넘어가지 않는다. 학습 후 실제로 직접 설명한 근거가 남았을 때만 상태를 변경한다.

## 3. 답변 구성 가이드 (전부 강제로 채우지 않음)

```text
문제와 Actor의 Goal:
시스템 Boundary:
핵심 책임과 협력:
입출력·상태 소유권:
성공 후 조건 / 깨지면 안 되는 규칙:
후보 설계와 Trade-off:
장애/복구 시나리오:
관측/검증 증거:
알려진 한계 / 모르는 부분:
```

예를 들어 **"외부 API 응답이 사라졌는데 중복 수행을 막으려면?"**이라는 공개·합성 질문이라면 `Flow → State Ownership → Invariant → Evidence`가 우선이며, 대량의 클래스 설계나 네트워크 프로토콜 전체 학습은 필수 선행조건이 아니다.

## 4. 공개 전에 점검

1. 예시는 **완전히 독립적인 합성 사례**인가?
2. 비공개 소스, 조직 내부 설정, 고객·서비스 식별자, API 응답/키, 사내 설계가 있는가? 있으면 제외한다.
3. 업무상 개발된 아이디어가 회사 자산일 가능성이 있는가? 불확실하면 공개를 보류한다.
4. 외부 자료에서 인용했다면 검증 가능한 출처가 있는가? 출처가 있어도 비공개 자산을 공개할 권한이 생기지는 않는다.
5. **Implemented / Learned / Proposed / Hypothesized / Verified**를 구분했는가?

## 후속 검증 과제

임의의 합성 시스템 질문에 대해 필요한 렌즈를 선정하고, **왜 다른 렌즈가 지금은 부차적인지** 설명한다. 이 활동의 성공 여부는 아직 검증하지 않았다.
