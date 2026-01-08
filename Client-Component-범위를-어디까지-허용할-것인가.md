
## 문제

App Router 기반 구조를 선택한 이후,
팀 내부에서는 자연스럽게 다음과 같은 논의가 이어졌다.

> **"그럼 어디까지를 Client Component로 두는 게 맞을까?"**

프로젝트 초반에는 상호작용이 필요한 화면을 기준으로 비교적 넓게 Client Component를 사용해도 큰 문제가 없어 보였다.

하지만 Drag & Drop, 모달, 카드 상세 등 기능이 추가되면서 Client Component가 페이지 단위까지 확장될 가능성이 보이기 시작했고, 이는 곧 구조 복잡도와 유지보수 부담으로 이어질 수 있다는 우려로 이어졌다.

특히 회의 과정에서 다음과 같은 문제의식이 공유되었다.

- 서버에서 받아온 데이터를 다시 클라이언트 상태로 옮겨 관리해야 하는가
- Client Component가 늘어날수록 책임 경계가 흐려지는 것은 아닌가
- 팀원마다 Client / Server 판단 기준이 달라질 위험은 없는가

이 시점에서 단순한 구현 편의가 아니라,
팀 차원의 명확한 기준이 필요하다는 문제가 드러났다.

<br>

## 고려한 선택지

- 페이지 단위를 Client Component로 구성
- 인터랙션이 있는 도메인 단위를 Client Component로 분리
- 최소 단위의 상호작용 영역만 Client Component로 제한


<br>

## 선택하지 않은 이유

페이지 단위 Client Component 구조는 구현은 단순하지만,
데이터 흐름과 렌더링 책임이 한곳에 몰리며
**App Router를 선택한 이유와 충돌한다는 의견이 나왔다.**

도메인 단위(Client Card / Client Column) 분리 역시 상황에 따라 기준이 흔들릴 수 있어 팀 전체가 동일하게 적용하기 어렵다는 문제가 있었다.

<br>

## 최종 결정

우리 팀은 **최소 상호작용 단위만 Client Component로 둔다**는 원칙을 세웠다.

- 페이지 및 데이터 패칭: Server Component
- Drag & Drop, 애니메이션, 이벤트 처리: Client Component
- UI 표현은 가능하면 Server Component 유지

이를 통해 서버 중심 구조를 유지하면서도 필요한 인터랙션은 확보하는 방식을 선택했다.

<br>

## 결정 근거 및 팀 액션

- Client Component에는 반드시 명확한 “이유”가 있도록 기준 합의
- 공통 컴포넌트 설계 시 Server/Client 역할을 명시
- 이후 라이브러리 선택(dnd-kit, framer-motion) 시에도 "Client 범위를 최소화할 수 있는가"를 주요 판단 기준으로 사용
