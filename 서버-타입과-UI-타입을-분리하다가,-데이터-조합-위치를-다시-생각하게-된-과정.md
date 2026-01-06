대시보드 상세 페이지에서 컬럼 목록 UI를 구현하던 중이었다.

처음에는 비교적 단순한 요구사항이었다. 서버에서 컬럼 목록을 받아와서 화면에 제목만 나열하면 됐다. 서버에서 내려오는 컬럼 데이터는 여러 필드를 가지고 있었지만, UI에서 실제로 사용하는 값은 `id`와 `title`뿐이었다.

이때 자연스럽게 떠올린 선택은 서버 타입과 UI 타입을 분리하는 것이었다. 서버에서 내려오는 데이터 구조는 API의 계약이고, UI에서 필요한 데이터는 화면 요구사항에 따라 달라질 수 있기 때문에, 이 둘을 같은 타입으로 묶어두는 것은 오히려 위험하다고 판단했다.

그래서 서버에서 내려오는 컬럼 타입은 그대로 두고, UI에서 사용할 전용 타입을 따로 정의했다. 그리고 서버 타입을 UI 타입으로 변환하는 매핑 함수를 하나 두었다. 이 구조는 꽤 깔끔하게 느껴졌다. 서버 데이터는 크고 복잡하지만, UI 컴포넌트는 필요한 데이터만 받아서 단순하게 렌더링할 수 있었기 때문이다.


<br><br>


## 매핑함수의 장점

또 하나 좋았던 점은 책임이 명확해졌다는 것이었다. 서버 타입은 API 응답 구조를 그대로 표현하는 역할만 하고, UI 타입은 화면에서 실제로 필요한 데이터만 표현한다. 이 둘의 역할이 분리되니, 어느 쪽이 바뀌어도 다른 쪽에 미치는 영향을 최소화할 수 있었다. 예를 들어 서버에서 컬럼 데이터에 새로운 필드가 추가되더라도, UI 타입과 컴포넌트는 영향을 받지 않는다. 반대로 화면 요구사항이 바뀌어 UI에서 필요한 값이 늘어나더라도, 서버 타입을 억지로 끌어다 쓰지 않아도 된다.

```tsx
// 서버에서 받은 타입
type ColumnServer = {
  id: number;
  title: string;
  teamId: string;
  dashboardId: number;
  createdAt: string;
  updatedAt: string;
};
```

```tsx
// UI에서 쓸 타입
type ColumnUI = {
  id: number;
  title: string;
};
```


<br><br>


## 매핑함수: 서버데이터 --> UI데이터로 변환

```tsx
export function mapColumnServerToUI(column: ColumnServer): ColumnUI {
  return {
    id: column.id,
    title: column.title,
  };
}
```


## 문제: column에 받는 데이터가 추가됨.

디자인을 보면, "컬럼 제목 옆에 해당 컬럼에 들어 있는 카드 개수를 같이 보여줘야 한다" 그런데 이 부분은 처음에 받아서 넘긴 'ColumnServer'에는 없는 내용이다.

'카드 개수는 컬럼 API가 아니라 카드 API에서 내려왔다.'

```tsx
const responseCardData = await Promise.all(columns.map((column) => getCards(column.id)));

const cardCounts = responseCardData.map((columns) => columns.totalCount);
```

- 컬럼 정보: getColumns
- 카드 개수: getCards

즉, 서로 다른 API 결과를 UI에서 함께 써야 하는 상황이 되었다.



## 처음 시도 – 데이터를 나눠서 props로 전달

```tsx
type ColumnListProps = {
  columns: ColumnUI[];
  totalCount: number[];
};
```

그리고 ColumnList 안에서 index를 기준으로 맞췄다.


### 이 방식의 문제점
이 구조에는 몇 가지 문제가 있었다.

**1. 연관된 데이터가 분리됨:** 컬럼과 카드 개수는 논리적으로 한 묶음인데, props는 두 개로 나뉘어 있음<Br>
**2. index 의존:** columns[0]과 totalCount[0]이 같은 컬럼이라는 전제가 코드에 숨어 있음<Br>
**3. 컴포넌트 책임 증가:** ColumnList는 "그리기"만 해야 하는데 → 데이터가 어떻게 맞물리는지까지 알아야 함

<Br><Br>



## 해결 – 페이지에서 데이터 조합을 끝낸다

그래서 다시 구조를 잡았다.
UI 타입을 다음과 같이 바꿨다.

```tsx
type ColumnUI = {
  id: number;
  title: string;
  cardCount: number;
};
```

그리고 서버에서 받아온 컬럼 데이터와 카드 API에서 받아온 카드 개수를 페이지 레벨에서 한 번만 조합했다.

이 조합 로직은 페이지에만 존재하고, 그 아래 컴포넌트들은 더 이상 서버 데이터나 카드 API의 존재를 알 필요가 없도록 했다. ColumnList는 이제 ColumnUI[]만 받으면 되었고, ColumnItem 역시 자신이 받은 데이터만 그대로 화면에 렌더링하면 됐다.

```tsx
const columnUIList: ColumnUI[] = columns.map((column, index) => ({
    id: column.id,
    title: column.title,
    cardCount: cardCounts[index],
  }));

<ColumnList columns={columnUIList} />
```

이렇게 바꾸고 나니 구조가 훨씬 편안해졌다.

1. 컴포넌트들은 더 이상 index를 신경 쓰지 않는다.<br>
2. 데이터가 어디서 왔는지도 모른다.<br>
3. 단지 "이미 UI에 맞게 정리된 데이터"를 받아서 그릴 뿐이다.<br>

무엇보다, 이후 요구사항이 더 늘어나더라도 대응이 쉬워졌다. 만약 컬럼에 또 다른 UI용 정보가 추가된다면, 페이지에서 ColumnUI를 만드는 로직만 수정하면 된다. 컴포넌트는 그대로 둔 채 말이다.


<br><br>


## 최종 문제 해결 결과

```tsx
// cardList/page.tsx

type ColumnListProps = {
  columns: ColumnUI[];
};

columns.map((column) => (
  <ColumnItem
    key={column.id}
    column={column}
  />
));
```



이번 경험을 통해 한 가지 원칙이 더 명확해졌다.

- UI 컴포넌트는 데이터를 조합하지 않는다.
- 데이터 조합은 페이지(컨테이너)에서 끝내고, 컴포넌트는 완성된 UI 모델만 받아야 한다.

처음에는 단순히 "count를 어떻게 넘기지?"라는 고민에서 시작했지만,<br>
**결국에는 데이터 모델의 책임을 어디에 둘 것인가에 대한 고민으로 이어졌다.** 그리고 그 답은, 지금 구조에서 가장 자연스러운 위치인 페이지 레벨이었다.

이제는 이 패턴을 다른 화면에서도 그대로 가져다 쓸 수 있을 것 같다.

