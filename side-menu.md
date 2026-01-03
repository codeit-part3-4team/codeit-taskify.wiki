# SideMenu 컴포넌트

> 대시보드 목록을 표시하는 사이드 메뉴 컴포넌트입니다. Logo, 대시보드 목록, Pagination으로 구성되며, 15개씩 자동 페이지네이션 처리됩니다.

---

## 📦 컴포넌트 목록

- [SideMenu](#sidemenu) - 메인 컴포넌트
- [DashboardItem](#dashboarditem) - 개별 대시보드 아이템

---

## SideMenu

### 📌 용도
대시보드 목록을 표시하고 페이지네이션을 제공하는 사이드 메뉴입니다.

**사용 페이지:**

- ❌ 랜딩 페이지, 인증 페이지를 제외한 모든 곳

### 🎨 구조

```
┌─────────────────┐
│  Logo           │  ← 로고 (반응형)
├─────────────────┤
│ Dash Boards  +  │  ← 헤더 + 추가 버튼
├─────────────────┤
│ ⚫ 대시보드 1 👑 │  ← 목록 (최대 15개)
│ ⚫ 대시보드 2    │
│ ⚫ 대시보드 3    │
│      ...        │
├─────────────────┤
│     <  >        │  ← Pagination (16개 이상일 때)
└─────────────────┘
```

### 🎯 사용법

```tsx
import SideMenu from '@/components/SideMenu/SideMenu';

<SideMenu
  dashboards={dashboards}
  selectedDashboardId={currentDashboardId}
  onDashboardClick={(id) => router.push(`/dashboard/${id}`)}
  onAddDashboardClick={() => setCreateModalOpen(true)}
/>
```

### 📋 Props

| Prop | Type | 필수 | 설명 |
|------|------|------|------|
| `dashboards` | `Dashboard[]` | ✅ | 전체 대시보드 목록 |
| `selectedDashboardId` | `number` | ❌ | 현재 선택된 대시보드 ID (선택 상태 표시) |
| `onDashboardClick` | `(id: number) => void` | ❌ | 대시보드 클릭 이벤트 |
| `onAddDashboardClick` | `() => void` | ❌ | 대시보드 추가 버튼 클릭 이벤트 |

**Dashboard 타입:**
```typescript
interface Dashboard {
  id: number;
  title: string;
  color: string;        // hex 코드 (예: "#7AC555")
  createdByMe: boolean; // 왕관 아이콘 표시 여부
}
```

### 🎨 구성 요소

#### 1. **상단: Logo**
- 자동 반응형 (Logo 컴포넌트)
- 데스크탑/태블릿: main-logo.svg
- 모바일: logo-symbol.svg

#### 2. **중단: 대시보드 목록**
- 헤더: "Dash Boards" + 추가 버튼
- 목록: 최대 15개까지 표시
- 스크롤: 목록 영역만 스크롤 가능

#### 3. **하단: Pagination**
- 표시 조건: 16개 이상일 때만
- 15개 이하: 버튼 없음
- PaginationButton 컴포넌트 사용

### 📱 반응형

| 화면 크기 | 너비 | Logo | Dash Boards | 대시보드 이름 | 왕관 | Pagination |
|----------|------|------|-------------|--------------|------|------------|
| 데스크탑 (1025px~) | 300px | main-logo | 표시 | 표시 | 표시 | 좌우 (< >) |
| 태블릿 (768px~1024px) | 160px | main-logo | 표시 | 표시 | 표시 | 좌우 (< >) |
| 모바일 (~767px) | 67px | symbol | 숨김 (+ 아이콘만) | **숨김** | **숨김** | **상하** (< 위, > 아래) |

### 💡 페이지네이션 규칙

**핵심: 15개씩 자동 페이지네이션**

| 대시보드 개수 | 페이지 수 | Pagination 버튼 |
|--------------|----------|----------------|
| 1~15개 | 1페이지 | ❌ 없음 |
| 16~30개 | 2페이지 | ✅ 있음 |
| 31~45개 | 3페이지 | ✅ 있음 |
| 46~60개 | 4페이지 | ✅ 있음 |

**예시:**
```typescript
// 10개 → 1페이지, 버튼 없음
dashboards.length = 10;  // ❌ Pagination 없음

// 15개 → 1페이지, 버튼 없음 (경계값)
dashboards.length = 15;  // ❌ Pagination 없음

// 16개 → 2페이지, 버튼 있음!
dashboards.length = 16;  // ✅ Pagination 있음
// 1페이지: 15개, 2페이지: 1개

// 50개 → 4페이지
dashboards.length = 50;  // ✅ Pagination 있음
// 총 4페이지 (50 ÷ 15 = 3.33 → 올림)
```

---

## DashboardItem

### 📌 용도
개별 대시보드를 표시하는 아이템 컴포넌트입니다.

**왜 분리했나요?**
- ✅ 관심사의 분리 (SideMenu는 레이아웃, DashboardItem은 개별 아이템)
- ✅ 재사용성 (검색 결과, 모달 등에서도 사용 가능)
- ✅ 테스트 용이성
- ✅ 스타일 관리 명확성

### 🎯 사용법

```tsx
import DashboardItem from '@/components/SideMenu/DashboardItem/DashboardItem';

<DashboardItem
  id={1}
  title="프로젝트 대시보드"
  color="#7AC555"
  createdByMe={true}
  isSelected={true}
  onClick={(id) => console.log(`대시보드 ${id} 클릭`)}
/>
```

### 📋 Props

| Prop | Type | 필수 | 설명 |
|------|------|------|------|
| `id` | `number` | ✅ | 대시보드 ID |
| `title` | `string` | ✅ | 대시보드 이름 |
| `color` | `string` | ✅ | 대시보드 색상 (hex) |
| `createdByMe` | `boolean` | ✅ | 내가 만든 대시보드 여부 (왕관 표시) |
| `isSelected` | `boolean` | ❌ | 선택 상태 (배경색 변경) |
| `onClick` | `(id: number) => void` | ❌ | 클릭 이벤트 |

### 🎨 구성 요소

```
┌────────────────────────────┐
│ ⚫ 대시보드 이름        👑 │
│ ColorChip + Title + Crown  │
└────────────────────────────┘
```

1. **ColorChip** (8px, small)
2. **Title** (대시보드 이름, ellipsis 처리)
3. **Crown** (내가 만든 대시보드만 표시)

### 🎨 상태별 스타일

**기본 상태:**
```css
background: transparent
border-left: 3px solid transparent
```

**Hover:**
```css
background: #FAFAFA
```

**Selected (선택됨):**
```css
background: #F1EFFD (연보라)
border-left: 3px solid #5534DA (보라)
```

### 📱 반응형

| 화면 | ColorChip | Title | Crown |
|------|-----------|-------|-------|
| 데스크탑 | 8px | 표시 | 표시 |
| 태블릿 | 8px | 표시 (작은 폰트) | 표시 (작은 크기) |
| 모바일 | 8px | **숨김** | **숨김** |

**모바일 레이아웃:**
```
┌──────┐
│  ⚫  │  ← Chip만 (중앙 정렬)
└──────┘
```

---

## 🎨 Design System

모든 스타일은 `components/design.css`의 변수를 사용합니다.

### 주요 색상:
```css
--white-ffffff: #FFFFFF;
--gray-787486: #787486;  /* 텍스트 */
--gray-d9d9d9: #D9D9D9;  /* 테두리 */
--gray-fafafa: #FAFAFA;  /* Hover 배경 */
--violet-5534da: #5534DA; /* 선택 테두리 */
--violet-8p: #F1EFFD;     /* 선택 배경 */
```

---

## 📂 파일 구조

```
src/components/SideMenu/
├── SideMenu.tsx              # 메인 컴포넌트
├── SideMenu.module.css
└── DashboardItem/
    ├── DashboardItem.tsx     # 서브 컴포넌트
    └── DashboardItem.module.css
```

**⚠️ 배럴 파일 없음**: 순환 참조 방지를 위해 전체 경로로 import

```tsx
// ✅ 올바른 사용
import SideMenu from '@/components/SideMenu/SideMenu';

// ❌ 잘못된 사용 (index.ts 없음)
import SideMenu from '@/components/SideMenu';
```

---

## 🔗 의존 컴포넌트

SideMenu는 다음 컴포넌트들을 사용합니다:

1. **Logo** (`@/components/Logo/Logo`)
   - 자동 반응형 로고

2. **ColorChip** (`@/components/Chip/ColorChip`)
   - size="small" (8px)
   - onClick 없음 (표시만)

3. **PaginationButton** (`@/components/Buttons/shared/PaginationButton/PaginationButton`)
   - size="small"
   - 좌우 또는 상하 배치 (반응형)

---

## 🧪 테스트

테스트 페이지 위치: `app/(test)/sidemenu/page.tsx`

```bash
# 개발 서버 실행
npm run dev

# 브라우저에서 접속
http://localhost:3000/sidemenu
```

### 테스트 케이스:

**케이스 1: 15개 (경계값)**
- ✅ 1페이지에 모두 표시
- ✅ Pagination 버튼 없음

**케이스 2: 50개**
- ✅ 총 4페이지
- ✅ Pagination 버튼 있음
- ✅ 페이지 이동 가능
- ✅ 첫/마지막 페이지에서 버튼 disabled

---

## 💡 사용 가이드

### 1. 기본 사용

```tsx
'use client';

import { useState } from 'react';
import SideMenu from '@/components/SideMenu/SideMenu';

export default function DashboardPage() {
  const [dashboards, setDashboards] = useState([
    { id: 1, title: "프로젝트", color: "#7AC555", createdByMe: true },
    { id: 2, title: "업무", color: "#760DDE", createdByMe: false },
  ]);

  return (
    <div style={{ display: 'flex' }}>
      <SideMenu
        dashboards={dashboards}
        selectedDashboardId={1}
        onDashboardClick={(id) => router.push(`/dashboard/${id}`)}
        onAddDashboardClick={() => setCreateModalOpen(true)}
      />
      <main>
        {/* 메인 컨텐츠 */}
      </main>
    </div>
  );
}
```

### 2. API 데이터 연동

```tsx
// API 응답 예시
const apiResponse = {
  dashboards: [
    {
      id: 1,
      title: "프로젝트 대시보드",
      color: "#7AC555",
      createdByMe: true,
    },
    // ...
  ],
};

<SideMenu
  dashboards={apiResponse.dashboards}
  selectedDashboardId={params.dashboardId}
  onDashboardClick={(id) => router.push(`/dashboard/${id}`)}
  onAddDashboardClick={() => setModalOpen(true)}
/>
```

### 3. 선택 상태 관리

```tsx
const currentDashboardId = Number(params.id); // URL에서 가져오기

<SideMenu
  dashboards={dashboards}
  selectedDashboardId={currentDashboardId}  // 선택 상태 표시
  onDashboardClick={(id) => router.push(`/dashboard/${id}`)}
  onAddDashboardClick={() => setModalOpen(true)}
/>
```

---

## ❓ 자주 묻는 질문

### Q1. 페이지네이션 개수를 변경하고 싶어요
A: `SideMenu.tsx`에서 `ITEMS_PER_PAGE` 상수를 변경하세요.

```typescript
// 현재: 15개
const ITEMS_PER_PAGE = 15;

// 변경: 20개
const ITEMS_PER_PAGE = 20;
```

### Q2. 대시보드 순서를 변경하고 싶어요
A: Props로 전달하기 전에 정렬하세요.

```typescript
// 최신순
const sortedDashboards = [...dashboards].sort((a, b) => b.id - a.id);

// 이름순
const sortedDashboards = [...dashboards].sort((a, b) => 
  a.title.localeCompare(b.title)
);

<SideMenu dashboards={sortedDashboards} ... />
```

### Q3. 빈 상태 (대시보드 없음)를 표시하고 싶어요
A: SideMenu는 빈 배열도 처리합니다. 커스텀 메시지를 원하면 조건부 렌더링하세요.

```tsx
{dashboards.length === 0 ? (
  <div>대시보드가 없습니다.</div>
) : (
  <SideMenu dashboards={dashboards} ... />
)}
```

### Q4. 모바일에서 SideMenu를 숨기고 싶어요
A: CSS 또는 조건부 렌더링으로 처리하세요.

```tsx
// 조건부 렌더링
const isMobile = window.innerWidth <= 767;

{!isMobile && <SideMenu ... />}
```

### Q5. 왕관 아이콘이 안 보여요
A: `createdByMe: true`인지 확인하고, `/icons/crown.svg` 파일이 있는지 확인하세요.

---

## 🐛 트러블슈팅

### 문제: Pagination 버튼이 안 보여요
**해결:**
- 대시보드가 16개 이상인지 확인
- PaginationButton import 경로 확인
- `showPagination` 로직 확인

### 문제: button 중첩 에러
**해결:**
- ColorChip은 항상 button이지만 disabled로 처리됨
- DashboardItem은 div + role="button"으로 구현됨

### 문제: 모바일에서 Pagination이 가로 배치됨
**해결:**
```css
@media (max-width: 767px) {
  .paginationArea > div {
    flex-direction: column !important;
    gap: 8px;
  }
}
```

---

## 📝 Changelog

### v1.0.0 (2026-01-03)
- SideMenu, DashboardItem 초기 구현
- 15개씩 자동 페이지네이션
- 반응형 디자인 (데스크탑/태블릿/모바일)
- Design System 변수 적용
- 관심사의 분리 (SideMenu ↔ DashboardItem)
