
- 관련 PR: [#26](https://github.com/codeit-part3-4team/codeit-taskify/pull/11#issue-3763438317)


## App Router를 사용하는데,,,

우리는 App Router 기반의 Next.js 프로젝트를 진행하고 있다. App Router의 가장 큰 장점은 서버 컴포넌트를 기본으로 사용하면서, 데이터 패칭과 렌더링을 서버에서 처리할 수 있다는 점이다. 그래서 이 구조를 제대로 활용하기 위해 가능한 한 서버 컴포넌트를 유지하고, `'use client'` 사용은 최소화하는 것을 목표로 삼았다.

<br>
<br>


## 기존 모달 컴포넌트의 문제

모달은 보통 isOpen 같은 상태값으로 열고 닫히며, React에서는 이 상태를 상위로 끌어올려 페이지나 `Context API`에서 관리하는 방식이 익숙하다. 하지만 App Router 환경에서는 이런 접근이 곧바로 문제로 이어졌다. 상태를 관리하기 위해 `'use client'`를 붙이는 순간, 해당 컴포넌트는 클라이언트 컴포넌트가 되고, 그 아래 트리 역시 클라이언트 컴포넌트로 동작하게 되기 때문이다. 서버 컴포넌트를 최대한 살리려는 목표와 정면으로 충돌하는 지점이었다.

처음에는 기존 React 방식대로 page나 Context에서 모달 상태를 관리하려고 시도했다. 하지만 그렇게 할수록 `'use client'`의 범위가 점점 넓어졌고, App Router를 사용하는 의미가 흐려지고 있다는 느낌을 지울 수 없었다. "상태를 상위에서 관리해야 한다"는 기존의 React 사고방식이 App Router에서는 그대로 적용되지 않는다는 사실을 이때 처음 체감하게 되었다.

이 문제를 해결하기 위해 공식 문서와 여러 블로그 글을 찾아보던 중, **모달을 상태가 아닌 라우팅의 문제로 다루는 방식**, 즉 `Parallel Routes`를 활용한 모달 구현 방식을 접하게 되었다. 모달을 열고 닫는 것을 `isOpen` 같은 클라이언트 상태로 관리하는 대신, 라우트의 분기로 표현하면 서버 컴포넌트 구조를 유지하면서도 모달 UI를 구현할 수 있다는 점이 인상적이었다.

<br>
<br>

## [Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)

`Parallel Routes`는 한 문장으로 말하면 **하나의 URL에 여러 개의 페이지 상태를 동시에 유지하기 위한 라우팅 구조**다. 모달을 생각하면 딱 맞다.
기존 `React`나 기존 `Next.js Pages Router` 에서는 URL하나가 페이지 하나였다. 하지만 Parallel Routes는 말 그대로 병렬 라우트다. 즉 우리가 보고있는 화면에 여러개의 URL이 보일 수 있다는 것이다.

<br>

### 용어부터..

#### Slot(슬롯)
Slot은 "같은 레이아웃 안에서 독립적으로 랜더링되는 영역"이다. Next.js에서는 `@폴더명`으로 정의한다. 중요한 점은 슬롯은 URL을 만들지 않는다는 것이다. 즉 `@modal`이라는 폴더가 있어도 URL에 `/@modal`은 나타나지 않는다.

#### children 슬롯
children은 사실상 암묵적인(implicit) 슬롯이다. app/page.tsx는 내부적으로 `@children/page.tsx와 같은 취급을 받는다. 그래서 Parallel Routes에서는 "children + 여러 개의 named slot"이 동시에 존재할 수 있다.

#### Active State (활성 상태)
Parallel Routes의 가장 중요한 개념이다. 각 슬롯은 자기만의 현재 페이지 상태를 가진다. 즉, 하나의 URL에 대해 여러 개의 "서브 페이지 상태"가 동시에 살아 있다.

<br>
<br>

### layout.tsx
코드로 보면서 이해해보면,
```tsx
// app/Layout.tsx
export default function Layout({ children, team, analytics }) {
  return (
    <>
      {children}
      {modal}
    </>
  )
}
```
Laout.tsx에는 기본적으로 {children}노드 되어있다. 이는 화면 기본페이지를 의미한다. 현재 코드에서는 그 외에 {modal}이라는 슬롯이 동시에 랜더링되고 있다.

<br>
<br>

### default.tsx
`default.tsx`는 **이 슬롯이 현재 URL에서 어디로 가야 할지 모를 때 보여줄 것**이다.

```tsx
// app/@modal/default.tsx
export default function Default() {
  return null
}
```
이 페이지를 작성하지 않으면 오류가 나게 되니 꼭 작성해야하며, 해당 슬롯이 활성화되지 않았을 때는 아무것도 랜더링 하지 말라는 명령으로 본다.

<br>
<br>

### 이제, 모달얘기로...

#### 기존 방식은,
기존 React 방식의 모달은 거의 다 똑같은 구조를 가진다. `isOpen`이라는 boolean 상태가 있고, 그 상태를 어디선가 관리한다. 페이지에서 관리하거나, 더 복잡해지면 context로 끌어올린다. 버튼을 누르면 setIsOpen(true), 닫으면 false. 화면에서는 {isOpen && <Modal />} 같은 식으로 조건부 렌더링을 한다. 이 방식은 컴포넌트 단위로만 보면 굉장히 자연스럽고 익숙하다. React를 배운 사람이라면 거의 본능처럼 떠올리는 패턴이다.

#### 이 방식에는 3가지, 해결할 수 없는 문제가 있다.

1. 뒤로가기
2. 새로고침
3. URL공유 불가
<BR>

첫 번째는 뒤로 가기다. 브라우저에서 뒤로 가기를 누르면 URL 히스토리만 바뀐다. 그런데 모달은 URL과 아무 관계가 없다. 그러면 어떻게 되냐면, "모달을 열기 전 페이지"로 돌아가는 게 아니라, 모달이 열린 상태 그대로 이전 페이지로 이동하거나, 아예 아무 변화가 없는 상황이 생긴다. 즉, 사용자 입장에서 기대하는 **"뒤로 가기 = 모달 닫기"**가 성립하지 않는다. 이건 버그가 아니라, 애초에 모달을 히스토리와 분리된 state로 관리했기 때문에 생기는 필연적인 결과다.
<BR>
<BR>
두 번째는 새로고침이다. 새로고침은 브라우저가 자바스크립트 메모리를 전부 날린다. state도, context도 전부 초기화된다. 그래서 모달은 무조건 닫힌다. 사용자가 "이 모달 상태 그대로 새로고침해서 다시 보고 싶다"거나, "누군가에게 이 화면을 그대로 공유하고 싶다"는 요구를 하는 순간, 기존 방식은 완전히 무력해진다. 왜냐하면 모달 상태는 오직 런타임 메모리에만 있고, URL에는 아무 정보도 남아 있지 않기 때문이다.
<BR>
<BR>
세 번째는 URL 공유 불가능이다. 이게 사실 가장 치명적라고 한다. 실제 서비스에서는 모달이 단순한 알림창이 아니라, '카드 상세', '글 상세', '이미지 미리보기', '로그인', '장바구니' 같은 의미 있는 화면인 경우가 많다. 그런데 기존 방식에서는 "지금 이 모달이 열린 상태"를 가리키는 URL이 없다. 그래서 공유를 하면 항상 "모달이 없는 기본 페이지"만 열리는 문제가 자주 발생해 왔다.

<BR>

### 실제 폴더구조/코드로 보자.

#### 기본적인 폴더 구조
```
src/app/
├── @modal
│   ├── default.tsx  // 모달이 없을 때 표시할 컴포넌트
│   └── page.tsx     // 모달 컴포넌트
├── layout.tsx       // 루트 레이아웃
└── page.tsx         // 메인 페이지
```

위 폴더 구조를 가지게 되면, `app/page.tsx` 화면 위에서 `@modal/page.tsx`가 보이게 된다.

<BR><BR>

#### login을 모달로 열려면?

```
app/
├─ layout.tsx
├─ page.tsx                ← 기본 페이지 (children 슬롯)
│
├─ login/
│  └─ page.tsx             ← 정식 /login 페이지 (전체 화면)
│
└─ @modal/
   ├─ default.tsx          ← 모달 안 열렸을 때
   ├─ (.)login/
   │  └─ page.tsx          ← 모달로 열리는 /login
   └─ [...catchAll]/
      └─ page.tsx          ← 모달 닫기용 안전장치
```

위 구조가 Parallel + Modal의 정석 패턴이라고 하니, 잘 알아두는게 좋다.
<BR><BR>
### 모달용 페이지 (Intercepting Route)
```tsx
// app/@modal/(.)login/page.tsx
import Modal from '@/components/Modal'
import Login from '@/components/Login'

export default function LoginModalPage() {
  return (
    <Modal>
      <Login />
    </Modal>
  )
}
```

여기서 핵심 포인트 3개

1. `(.)login` → /login을 가로채서(intercept) 모달로 렌더링

2. Login 컴포넌트는 그대로 재사용 → 모달이든 페이지든 "내용은 같다"

3. `<Modal>`은 UI 껍데기일 뿐 → 진짜 상태는 "라우트"가 들고 있음

<BR><BR>
### Modal 컴포넌트 — 상태 없음, 오직 라우터
```tsx
'use client'

import { useRouter } from 'next/navigation'

export default function Modal({ children }: { children: React.ReactNode }) {
  const router = useRouter()

  return (
    <div className="modal-overlay">
      <button onClick={() => router.back()}> // 뒤로가기: url이동
        닫기
      </button>
      <div className="modal-content">
        {children}
      </div>
    </div>
  )
}
```
<br><br>

### catch-all — "모달이 남아버리는 사고" 방지
```
// app/@modal/[...catchAll]/page.tsx
export default function CatchAll() {
  return null
}
```

이 파일은 왜 필요하냐면, Parallel Routes는 클라이언트 이동 시 슬롯을 계속 유지하려는 성질이 있다. 그래서 `/login → /dashboard`로 가도 @modal 슬롯이 계속 살아 있으려고 한다.

이 catch-all은 "@modal 슬롯은 어떤 경로로 가든 기본적으로 아무것도 보여주지 마라"

이거 없으면 페이지 url을 이동했는데 모달이 안 닫히는 사고가 난다고 한다.

<Br><br>
### 정리

이번 모달 구현에서는 App Router 환경에서 서버 컴포넌트를 최대한 유지한다는 전제를 가장 우선에 두었다. 이 전제 때문에 기존 React에서 흔히 사용하던 isOpen 기반의 모달 상태 관리 방식으로 했다가 자연스럽게 구조를 바꾸게 되었다. 모달의 열림과 닫힘을 클라이언트 상태로 관리하는 순간 'use client'가 전파되고 이는 곧 서버 컴포넌트 구조를 무너뜨리는 결과로 이어졌기 때문이다.

해결 방법으로는 모달을 상태가 아닌 라우팅의 관점에서 정의하는 방식을 선택했다. Parallel Routes를 사용해 모달 전용 슬롯을 구성하고, 모달의 열림 여부를 특정 슬롯이 활성화되었는지로 판단하도록 구조를 재정리했다. layout.tsx에서는 기본 페이지를 담당하는 children 슬롯과 모달을 담당하는 @modal 슬롯을 병렬로 렌더링하도록 구성하여, 기본 화면 위에 모달이 자연스럽게 얹히는 형태를 만들었다.

이 과정에서 모달이 비활성 상태일 때의 기본 동작을 명확히 하기 위해 @modal/default.tsx에서는 null을 반환하도록 설정했다.

동일한 URL을 페이지로도, 모달로도 사용할 수 있도록 Intercepting Routes 패턴을 적용할 수 있다. 이를 통해 클라이언트 네비게이션으로 접근할 경우에는 /login이 모달로 렌더링되고, 새로고침이나 직접 접근 시에는 정식 페이지로 렌더링되도록 동작을 분리할 수 있다.

이 방법으로 모달 컴포넌트 자체는 'use client'가 필요한 최소한의 영역으로 한정될 수 있고, 내부에서는 별도의 상태를 두지 않고 router.back()을 통해 닫힘 동작만을 처리하도록 역할을 명확히 할 수 있다.

그 결과 모달의 열림과 닫힘은 컴포넌트 상태가 아닌 URL 히스토리와 직접 연결되었고, 뒤로 가기, 새로고침, URL 공유와 같은 브라우저 기본 동작들이 추가적인 예외 처리 없이 일관되게 동작할 수 있게 된다. 최종적으로 'use client' 사용 범위는 최소화된 채 페이지와 데이터 패칭 로직은 서버 컴포넌트로 유지할 수 있는 구조로 정리될 수 있다.
