# 06 — System Boundary, Responsibility & Collaboration

> **신규 보충 참고 지식 · [미학습]** 이 문서의 존재는 학습·구현·면접 설명 역량을 증명하지 않는다. [학습 근거 대장](10-learning-evidence-and-open-questions.md)에서 확인한다.
> 선행: [Problem / Actor / Use Case](02-system-thinking.md) → 후속: [Data Flow & State](07-data-flow-and-state-ownership.md).

## 1. System Boundary — 무엇을 책임질 것인가?

**정의:** 시스템의 안과 밖을 구분하고, 외부 주체/시스템과의 계약 및 책임이 시작·종료되는 지점을 정하는 것.

- **목적:** 내부 구현 논의 전에 *누가 어떤 결과를 보장하는지* 명확히 한다.
- **아키텍처 역할:** 인증·외부 API·영속 데이터·운영자 행동 중 어떤 책임을 우리 시스템이 갖는지 구분한다.
- **연결:** Actor의 Goal/Use Case가 먼저이고, Boundary가 정해져야 책임 배분·인터페이스·데이터 흐름을 검토할 수 있다.

### 공개용 합성 예시

사용자가 프로필 사진을 등록하는 시스템을 가정한다.

```text
User (외부 Actor)
    |
    | 사진 등록 요청 / 처리 결과
    v
+-------- 우리의 서비스 Boundary --------+
| 요청 검증 → 저장 작업 조정 → 상태 조회 |
+---------------------------------------+
                   |
                   | 객체 저장·조회 계약
                   v
          외부 Object Storage
```

스토리지에 파일을 실제로 보존하는 책임과, 파일의 등록 여부를 사용자에게 올바르게 알려줄 책임은 서로 다르다. 실패 시 누가 복구를 조정할지도 계약으로 정해야 한다.

**검토 질문:** 서버가 성공 응답을 반환했는데 외부 저장소가 보존에 실패했다면, 누구의 성공 조건이 깨졌는가? 어느 지점까지 우리 시스템 책임인가?

## 2. Responsibility / Role / Collaboration

- **Responsibility:** 시스템 또는 컴포넌트가 이행해야 할 행동·보장.
- **Role:** 특정 협력에서 책임을 맡는 참여자의 자리. 사람 Actor의 역할과 내부 컴포넌트의 역할은 **서로 다른 추상화 수준**이다.
- **Collaboration:** 한 역할만으로 목표를 달성할 수 없을 때 역할 간 계약에 따라 요청/응답/상태 변경이 연결되는 과정.

예시(정답 아키텍처가 아닌 후보): `API Handler`는 요청 계약, `Profile Service`는 사용 사례 조정, `Storage Adapter`는 외부 저장 API 호출, `Repository`는 파일 메타데이터 저장을 담당할 수 있다. 책임 분리는 시스템 요구·장애 조건에 맞춰 검증해야 한다.

```text
Actor Goal
  → System Responsibility
  → Role & Interface
  → Collaboration
  → Observable Result / Guarantee
```

### 주의할 오해

- 화면·프레임워크·클래스 이름만 보고 책임 경계를 결정하지 않는다.
- `Actor = Component`로 취급하지 않는다. 사용자/운영자는 외부 Actor이고 Adapter/Repository는 시스템 내부 Role일 수 있다.
- 클래스 파일이 나뉘었다는 사실만으로 결합도가 낮거나 좋은 모듈화라는 증거가 되지 않는다.
- 외부 시스템의 상태가 우리 DB의 상태와 같을 것이라는 가정을 계약으로 치환하지 않는다. 참고: [State Ownership](07-data-flow-and-state-ownership.md), [Reliability](05-use-case-flows-and-reliability.md).

## 3. Interface / Dependency Direction — 보충 참고

**인터페이스 계약:** 입력, 출력, 오류, 인증, 재시도 가능 여부, 상태 소유권을 명시한다. 외부 제공자를 교체할 가능성이 있다면 고수준 정책을 특정 구현에 직접 묶지 않는 추상화(DIP)를 고려할 수 있다. 단, 교체 가능성·운영 비용·복잡도를 비교하지 않고 추상화를 추가하지 않는다.

**면접 검증 질문:** "요구사항이 바뀌거나 외부 API가 장애를 일으키면 어느 모듈까지 영향을 받는가? 경계와 계약을 어떻게 결정했는가?"

## 학습 상태와 확인 과제

- Boundary / Responsibility / Role / Collaboration의 정의가 기존 [02](02-system-thinking.md)에 **기록되어 있음**은 확인.
- 하지만 이 채팅의 확인 가능한 Q&A에서는 **독립적인 경계 설계 및 협력 명세 설명 검증이 완료되지 않음**. 따라서 **[미학습]**(본격적인 교시 미진행).
- 이후 학습 시 합성 사례에 대해 *Actor / Boundary / Responsibility / Role / Contract / Failure Owner*를 스스로 식별하는 과제를 진행한다. 아직 과제 정답을 확정하지 않는다.
