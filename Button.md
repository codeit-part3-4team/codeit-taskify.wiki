# Taskify 버튼 컴포넌트 가이드

## 1. LoginButton
<img width="595" height="465" alt="image" src="https://github.com/user-attachments/assets/9aac5ca3-7796-455a-9a19-bdc9aa603b48" />

**용도**: 로그인 및 회원가입 페이지에서 사용하는 메인 액션 버튼

**Props**
- `size`: "large" | "small"
  - large: 520×50px
  - small: 351×50px
- `variant`: "active" | "inactive"
  - active: 보라색 배경 (#5534DA), 흰색 텍스트
  - inactive: 회색 배경 (#F4F4F4), 회색 텍스트 (#9FA6B2)

**사용 예시**
```tsx
<LoginButton size="large" variant="active">
  로그인
</LoginButton>
```

**반응형 대응**
- 모바일(743px 이하)에서는 모든 사이즈가 너비 351px로 조정

---

## 2. ModalButton
<img width="499" height="827" alt="image" src="https://github.com/user-attachments/assets/d9830c3a-9bfc-4753-82d6-77de0e7f7e77" />

**용도**: 모달 하단의 확인/취소 버튼

**Props**
- `variant`: "primary" | "secondary"
  - primary: 보라색 배경 (#5534DA), 흰색 텍스트
  - secondary: 흰색 배경, 회색 테두리 (#D9D9D9), 검은색 텍스트
- `size`: "large" | "small"
  - large: 120×48px
  - small: 138×42px

**사용 예시**
```tsx
<ModalButton variant="secondary" size="small">
  취소
</ModalButton>
<ModalButton variant="primary" size="small">
  확인
</ModalButton>
```

---

## 3. TextButton
<img width="413" height="517" alt="image" src="https://github.com/user-attachments/assets/dcb1df13-534f-4f98-96eb-e9a371453c1e" />

**용도**: 텍스트만 있는 작은 액션 버튼 (삭제, 댓글 입력 등)

**Props**
- `size`: "large" | "small"
  - large: height 32px
  - small: 삭제 52×32px, 댓글 84×28px
- `variant`: "delete" | "comment"
  - 둘 다 동일한 스타일 (보라색 텍스트 #5534DA)

**사용 예시**
```tsx
<TextButton size="large" variant="delete">
  삭제
</TextButton>
<TextButton size="small" variant="comment">
  입력
</TextButton>
```

---

## 4. PaginationButton
<img width="309" height="518" alt="image" src="https://github.com/user-attachments/assets/36a4f5e9-4cec-4246-9281-675857f04223" />

**용도**: 목록 하단의 페이지 이동 버튼 (이전/다음)

**Props**
- `size`: "large" | "small"
  - large: 각 버튼 40×40px
  - small: 각 버튼 36×36px
- `prevDisabled`: boolean - 이전 버튼 비활성화 여부
- `nextDisabled`: boolean - 다음 버튼 비활성화 여부
- `onPrevClick`: () => void - 이전 버튼 클릭 핸들러
- `onNextClick`: () => void - 다음 버튼 클릭 핸들러

**사용 예시**
```tsx
<PaginationButton
  size="large"
  prevDisabled={false}
  nextDisabled={false}
  onPrevClick={() => console.log('이전')}
  onNextClick={() => console.log('다음')}
/>
```

**특징**
- 좌우 화살표 아이콘 포함
- 비활성화 시 화살표 색상이 회색(#D9D9D9)으로 변경
- 두 버튼이 하나로 결합된 형태

---

## 5. ActionButton
<img width="438" height="814" alt="image" src="https://github.com/user-attachments/assets/c65a8c86-2cc7-4b7e-9063-4b83ab415d88" />

**용도**: 할 일 카드의 수락/거절 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile"
  - desktop: 84×32px
  - tablet: 72×30px
  - mobile: 109×32px
- `variant`: "confirm" | "deny"
  - confirm: 보라색 배경 (#5534DA), 흰색 텍스트
  - deny: 흰색 배경, 회색 테두리 (#D9D9D9)

**사용 예시**
```tsx
<ActionButton size="desktop" variant="deny">
  거절
</ActionButton>
<ActionButton size="desktop" variant="confirm">
  수락
</ActionButton>
```

**반응형 텍스트**
- Desktop/Tablet: 14px
- Mobile: 12px

---

## 6. AddColumnButton
<img width="591" height="420" alt="image" src="https://github.com/user-attachments/assets/354b1978-8ab8-4e60-8e91-8e96d3bc476a" />

**용도**: 대시보드에 새로운 칼럼을 추가하는 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile"
  - desktop: 354×70px
  - tablet: 544×70px
  - mobile: 284×66px

**사용 예시**
```tsx
<AddColumnButton size="desktop" />
```

**특징**
- "새로운 칼럼 추가하기" 텍스트와 보라색 '+' 칩 포함
- Desktop/Tablet: 22px 칩, 18px 폰트
- Mobile: 20px 칩, 16px 폰트

---

## 7. AddTodoButton
<img width="578" height="326" alt="image" src="https://github.com/user-attachments/assets/e72dc4c9-cae9-4f5b-8421-e855f03b754e" />

**용도**: 칼럼 내에 새로운 할 일을 추가하는 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile"
  - desktop: 314×40px
  - tablet: 544×40px
  - mobile: 284×32px

**사용 예시**
```tsx
<AddTodoButton size="desktop" />
```

**특징**
- 보라색 '+' 칩만 표시 (텍스트 없음)
- Desktop/Tablet: 22px 칩
- Mobile: 20px 칩

---

## 8. DashboardButton
<img width="428" height="862" alt="image" src="https://github.com/user-attachments/assets/999a1760-f11a-4df6-98bd-ea93cb238d98" />

**용도**: 사이드바의 대시보드 목록 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile" (모두 332×70px)
- `color`: "green" | "purple" | "orange" | "blue" | "pink" - 왼쪽 점 색상
- `showCrown`: boolean - 왕관 아이콘 표시 여부 (생성자 표시)
- `children`: string - 대시보드 이름

**사용 예시**
```tsx
<DashboardButton size="desktop" color="green" showCrown={true}>
  비브리지
</DashboardButton>
```

**특징**
- 컬러 점 + 대시보드 이름 + (왕관) + 오른쪽 화살표 구성
- 왕관 크기: Desktop 16px, Tablet 14px, Mobile 12px
- 텍스트 크기: Desktop/Tablet 16px, Mobile 14px

---

## 9. AddDashboardButton
<img width="395" height="432" alt="image" src="https://github.com/user-attachments/assets/7bb3a5c5-5e9d-4a5a-93d9-e10e4ccc9bd8" />

**용도**: 새로운 대시보드를 추가하는 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile"
  - desktop: 332×70px
  - tablet: 247×68px
  - mobile: 260×58px

**사용 예시**
```tsx
<AddDashboardButton size="desktop" />
```

**특징**
- "새로운 대시보드" 텍스트와 보라색 '+' 칩 포함
- Desktop/Tablet: 22px 칩, 16px 폰트
- Mobile: 20px 칩, 14px 폰트

---

## 10. DeleteDashboardButton
<img width="406" height="404" alt="image" src="https://github.com/user-attachments/assets/ab3a77bf-0b33-44e2-85ef-f055dc38e63f" />

**용도**: 대시보드를 삭제하는 버튼

**Props**
- `size`: "desktop" | "tablet" | "mobile"
  - desktop/tablet: 320×62px
  - mobile: 284×52px

**사용 예시**
```tsx
<DeleteDashboardButton size="desktop" />
```

**특징**
- "대시보드 삭제하기" 고정 텍스트
- Desktop/Tablet: 18px 폰트
- Mobile: 16px 폰트
- 회색 테두리 (#D9D9D9), 흰색 배경

---

## 공통 사항

### 색상 팔레트 - 칩 추가 시 하드코딩에서 변경 예정
- 주요 보라색: `#5534DA`
- 테두리 회색: `#D9D9D9`
- 비활성 배경: `#F4F4F4`
- 비활성 텍스트: `#9FA6B2`
- 검은색 텍스트: `#333236`

### 폰트
- Font Family: Pretendard
- Font Weights: 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold)

### 공통 기능
- 모든 버튼에 hover 효과 적용
- disabled 상태 지원
- onClick 핸들러 지원
- className props로 추가 스타일링 가능