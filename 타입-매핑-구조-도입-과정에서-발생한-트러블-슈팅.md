- 관련 이슈: [#9](https://github.com/codeit-part3-4team/codeit-taskify/issues/9#issue-3762929759)
- 관련 PR: [#11](https://github.com/codeit-part3-4team/codeit-taskify/pull/11#issue-3763438317)

---

## 배경

이번 작업에서는 서버에서 내려오는 데이터를 UI에서 그대로 사용하는 방식이 아니라, 서버 응답 타입과 클라이언트(UI)에서 사용하는 타입을 분리하고, 그 사이를 매핑 함수로 연결하는 구조를 도입하려고 했다. 목적은 명확했다.

나중에 문제가 발생했을 때 책임 범위를 분리하고, 에러가 발생했을 때 어느 계층에서 문제가 생긴 것인지 빠르게 판단하기 위함이었다. 서버 응답 구조 변경, 필드명 변경, UI 요구사항 변경이 서로 영향을 최소화하도록 하기 위한 설계였다.

그래서 다음과 같은 구조를 먼저 설계했다.

// CardModal.types.ts
- 서버 응답을 그대로 표현하는 타입: `CardServerResponse`
- UI 컴포넌트가 사용하는 타입: `CardModalUI`
- 서버 → UI로 데이터를 변환하는 매핑 함수: `mapCardToModalUI`

```tsx
// 서버타입
export interface CardServerResponse {
  id: number;
  title: string;
  description: string;
  tags: string[];
  dueDate: string;
  assignee: {
    id: number;
    nickname: string;
    profileImageUrl: string;
  };
  imageUrl: string;
  teamId: string;
  columnId: number;
  createdAt: string;
  updatedAt: string;
}

export interface GetCardsResponse {
  cursorId: number;
  totalCount: number;
  cards: CardServerResponse[];
}




// 클라이언트 타입
export interface CardModalUI {
  title: string;
  description: string;
  tags: string[];
  dueDateText: string;
  assigneeName: string;
  assigneeProfileUrl: string;
  imageUrl?: string;
}


// 데이터 매핑 함수
export function mapCardToModalUI(
  card: CardServerResponse
): CardModalUI {
  return {
    title: card.title,
    description: card.description,
    tags: card.tags,
    dueDateText: card.dueDate ??,
    assigneeName: card.assignee?.nickname,
    assigneeProfileUrl: card.assignee?.profileImageUrl,
    imageUrl: card.imageUrl,
  };
}
```


## 문제

문제는 이 구조를 실제 데이터와 함께 처음 적용해보는 상황에서 발생했다.

타입과 매핑 함수는 먼저 작성해두었지만, 이 구조가 실제로 어떻게 동작하는지에 대한 감각적인 이해가 부족한 상태였다. 그래서 "실제 서버 데이터를 한 번 받아서 매핑해보면 바로 이해가 될 것"이라고 판단했다.

하지만 카드 데이터 하나를 받아보기 위해 필요한 선행 조건이 생각보다 많았다.

- 회원가입
- 로그인
- 대시보드 생성
- 컬럼 생성
- 카드 생성

단순히 GET 요청 하나를 확인하고 싶었지만, 그 이전에 POST 요청으로 데이터 생성부터 해야 하는 구조였다. 그래서 임시로 HTTP 요청을 담당하는 파일을 하나 만들고, 카드 생성을 위한 POST 요청부터 직접 호출하기 시작했다.

```http
POST https://sp-taskify-api.vercel.app/20-4/dashboards
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjQ4NywidGVhbUlkIjoiMjAtNCIsImlhdCI6MTc2Njc0NDY0NSwiaXNzIjoic3AtdGFza2lmeSJ9.HOjAslVpV5SaFhwCb1ankip7UyjIQ3hEDPgQHrKCnFg

{
  "title": "대시보드 테스트",
  "color": "#1fECe4"
}

###

POST https://sp-taskify-api.vercel.app/20-4/columns
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjQ4NywidGVhbUlkIjoiMjAtNCIsImlhdCI6MTc2Njc0NDY0NSwiaXNzIjoic3AtdGFza2lmeSJ9.HOjAslVpV5SaFhwCb1ankip7UyjIQ3hEDPgQHrKCnFg

{
  "title": "컬럼 테스트",
  "dashboardId": 17226
}


###
POST https://sp-taskify-api.vercel.app/20-4/cards
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjQ4NywidGVhbUlkIjoiMjAtNCIsImlhdCI6MTc2Njc0NDY0NSwiaXNzIjoic3AtdGFza2lmeSJ9.HOjAslVpV5SaFhwCb1ankip7UyjIQ3hEDPgQHrKCnFg

{
  "dashboardId": 17226,
  "columnId": 58140,
  "title": "카드 테스트",
  "description": "컬럼에 카드 생성"
}

###
POST https://sp-taskify-api.vercel.app/20-4/users
Content-Type: application/json

{
  "email": "test100@test.com",
  "nickname": "test100",
  "password": "test100!"
}

###

POST https://sp-taskify-api.vercel.app/20-4/auth/login
Content-Type: application/json

{
  "email": "test100@test.com",
  "password": "test100!"
}
```

이후 카드 조회를 위한 GET 요청을 위해 `api.ts`파일을 만들어 `getCardsByColumn`이라는 함수를 만들었다. 이때의 타입은 서버에서 받는 값이기 때문에 미리 만들어둔 `CardServerResponse`를 타입으로 지정했다. 그리고 page.tsx(테스트페이지)에선 useEffect로 실제 데이터를 받아오는 `fetchCards`함수를 구현해 get요청시 필요한 컬럼 아이디값과 accessToken을 보내 데이터를 받아오려했다.

```tsx

// api.ts
import { GetCardsResponse } from "@/components/Modals/CardModal/CardModal.types";

const API_URL = "https://sp-taskify-api.vercel.app/20-4/cards";

export async function getCardsByColumn(
  columnId: number,
  accessToken: string
): Promise<GetCardsResponse> {
  const res = await fetch(`${API_URL}?columnId=${columnId}`, {
    headers: {
      Authorization: `Bearer ${accessToken}`,
    },
  });

  if (!res.ok) throw new Error("카드 조회 실패");
  return res.json();



// page.tsx
const [cardData, setCardData] = useState<CardModalUI | null>(null);

  useEffect(() => {
    async function fetchCards() {
      const data = await getCardsByColumn(
        58140,
'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjQ4NywidGVhbUlkIjoiMjAtNCIsImlhdCI6MTc2Njc0NDY0NSwiaXNzIjoic3AtdGFza2lmeSJ9.HOjAslVpV5SaFhwCb1ankip7UyjIQ3hEDPgQHrKCnFg',
      );
      setCardData(data);
    }

    fetchCards();
  }, []);
}
```

**하지만, 번번히 GET 요청이 계속 실패했다.**


## 문제 해결

결론부터 말하자면, 타입매핑이 제대로 되지 않았었던게 문제였다.
미리 정의해둔 타입들과 실제 받아오는 타입(response 데이터)을 비교했을 때의 구조를 정확히 파악하지 못한게 화근이었다.

```tsx
// page.tsx
export default function ModalTest() {
  const [modalIsOpen, setModalIsOpen] = useState<boolean>(false);
  const [cardData, setCardData] = useState<CardModalUI | null>(null);

  useEffect(() => {
    async function fetchCards() {
      const data = await getCardsByColumn(
        58140,
        'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NjQ4NywidGVhbUlkIjoiMjAtNCIsImlhdCI6MTc2Njc0NDY0NSwiaXNzIjoic3AtdGFza2lmeSJ9.HOjAslVpV5SaFhwCb1ankip7UyjIQ3hEDPgQHrKCnFg',
      );
      const card = data.cards[0]; ←←←←←←←←←←←←←←←←←←← response 데이터 구조 파악 후 적용
      const modalUIData = mapCardToModalUI(card);  ←←←←←←←←←←←←←←←←←←← 서버에서 받아온 데이터를 매핑해 Client데이터 구조로 변경 후 modalUIData 변수에 데이터 저장

      setCardData(modalUIData); ←←←←←←←←←←←←←←←←←←← state로 데이터 관리
    }

    fetchCards();
  }, []);
```


예를 들어, 데이터가 `[]`로 묶여 있다거나, `null`값이 들어오면서 오류가 나거나 하는 문제들이 여러가지 발생하면서 꼬인 실타래를 푸는데 시간이 오래 걸렸다.

아무래도 타입을 분리하고 매핑까지 하는과정이 처음이다보니, 삽질을 했던 것.

```tsx
// 서버타입
export interface CardServerResponse {
  id: number;
  title: string;
  description: string;
  tags: string[];
  dueDate: string;
  assignee: {
    id: number;
    nickname: string;
    profileImageUrl: string;
  } | null;
  imageUrl: string;
  teamId: string;
  columnId: number;
  createdAt: string;
  updatedAt: string;
}

export interface GetCardsResponse {
  cursorId: number;
  totalCount: number;
  cards: CardServerResponse[];
}




// 클라이언트 타입
export interface CardModalUI {
  title: string;
  description: string;
  tags: string[];
  dueDateText: string;
  assigneeName: string | null; ←←←←←←←← null 추가
  assigneeProfileUrl: string | null; ←←←←←←←← null 추가
  imageUrl?: string;
}


// 데이터 매핑 함수
export function mapCardToModalUI(
  card: CardServerResponse
): CardModalUI {
  return {
    title: card.title,
    description: card.description,
    tags: card.tags,
    dueDateText: card.dueDate ?? null, ←←←←←←←←←←←←←← ??처리
    assigneeName: card.assignee?.nickname ?? null, ←←←←←←←←←←←←←← ??처리
    assigneeProfileUrl: card.assignee?.profileImageUrl ?? null, ←←←←←←←←←←←←←←←← ??처리
    imageUrl: card.imageUrl,
  };
}
```


## 해결 과정(이후에도 적용)

타입 매핑과 더불어 api get요청을 하려고 할때, 주의해야 할 사항으로는

1. 실제로 response되는 데이터의 구조와 내가 정의한 타입 구조가 맞는지 정확히 확인해봐야 한다.
2. 생성 시 필수값이 아닌 사항들은 예외로 ??(null 병합 연산자) 처리를 해 주어야 한다.
3. 마지막으로 서버 응답에서 한번 더 `{}, []`로 감싸져 있는경우도 있기 때문에 이 부분도 유의해서 봐야 한다.



## 결론
- 천천히 하자. 콘솔 찍어가면서...






