# Gnb 컴포넌트

> 전역 네비게이션 바(Global Navigation Bar) 컴포넌트 시스템입니다. Compound Component 패턴을 사용하여 유연하게 구성할 수 있으며, 페이지별 변형(variants)을 제공합니다.

---

## 📦 컴포넌트 목록

- [Gnb (Base)](#gnb-base) - 기본 Gnb 컴포넌트
- [DashboardDetailGnb](#dashboarddetailgnb) - 대시보드 상세 페이지용
- [DashboardGnb](#dashboardgnb) - 대시보드 목록 페이지용
- [MyPageGnb](#mypagegnb) - 마이페이지용
- [LandingGnb](#landinggnb) - 랜딩 페이지용

---

## Gnb (Base)

### 📌 용도
Compound Component 패턴으로 구성된 기본 Gnb 컴포넌트입니다. 
Left, Center, Right 영역을 자유롭게 구성할 수 있습니다.

<img width="1285" height="635" alt="스크린샷 2026-01-03 202708" src="https://github.com/user-attachments/assets/0d49fa0f-be2b-4de1-9aab-2cc736f1a77a" />


### 🎯 사용법

```tsx
import Gnb from '@/components/Gnb/Gnb';

<Gnb>
  <Gnb.Left>
    {/* 좌측 컨텐츠 */}
  </Gnb.Left>
  
  <Gnb.Center>
    {/* 중앙 컨텐츠 (선택) */}
  </Gnb.Center>
  
  <Gnb.Right>
    {/* 우측 컨텐츠 */}
  </Gnb.Right>
</Gnb>
```

### 📋 Props

**Gnb:**
| Prop | Type | Default | 설명 |
|------|------|---------|------|
| `children` | `ReactNode` | - | Left, Center, Right 서브 컴포넌트 |
| `className` | `string` | `''` | 추가 CSS 클래스 |

**Gnb.Left / Gnb.Center / Gnb.Right:**
| Prop | Type | Default | 설명 |
|------|------|---------|------|
| `children` | `ReactNode` | - | 영역 내 컨텐츠 |
| `className` | `string` | `''` | 추가 CSS 클래스 |

### 🎨 구조

```
┌─────────────────────────────────────────────┐
│  Left          Center          Right        │
│  (고정)        (flex: 1)       (고정)       │
└─────────────────────────────────────────────┘
```

### 🎨 디자인
- **높이**: 70px (데스크탑), 56px (모바일)
- **배경**: `#FFFFFF`
- **테두리**: 하단 1px solid `#D9D9D9`
- **padding**: 0 70px (데스크탑), 0 24px (태블릿/모바일)

### 💡 팁
- Center는 선택적 (없어도 됨)
- Left, Right는 flex-shrink: 0 (고정 크기)
- Center는 flex: 1 (남은 공간 차지)

---

## DashboardDetailGnb

### 📌 용도
대시보드 상세 페이지에서 사용하는 Gnb입니다.
- 대시보드 제목 표시
- 멤버 관리 기능
- 초대된 멤버 목록 표시

<img width="1735" height="120" alt="스크린샷 2026-01-03 203027" src="https://github.com/user-attachments/assets/a945ad10-144f-46a6-8e63-97331c7bdfa2" />


### 🎯 사용법

```tsx
import DashboardDetailGnb from '@/components/Gnb/variants/DashboardDetailGnb/DashboardDetailGnb';

<DashboardDetailGnb
  dashboardTitle="프로젝트 대시보드"
  dashboardColor="#5534DA"
  members={[
    { id: 1, nickname: "홍길동", profileImageUrl: null },
    { id: 2, nickname: "김철수", profileImageUrl: "https://..." }
  ]}
  currentUser={{ nickname: "공상우", profileImageUrl: null }}
  onManageClick={() => router.push('/dashboard/123/edit')}
  onInviteClick={() => setInviteModalOpen(true)}
/>
```

### 📋 Props

| Prop | Type | 필수 | 설명 |
|------|------|------|------|
| `dashboardTitle` | `string` | ✅ | 대시보드 제목 |
| `dashboardColor` | `string` | ✅ | 대시보드 색상 (hex) |
| `members` | `Member[]` | ✅ | 초대된 멤버 목록 |
| `currentUser` | `User` | ✅ | 현재 사용자 정보 |
| `onManageClick` | `() => void` | ❌ | 관리 버튼 클릭 핸들러 |
| `onInviteClick` | `() => void` | ❌ | 초대하기 버튼 클릭 핸들러 |

**Member 타입:**
```typescript
interface Member {
  id: number;
  nickname: string;
  profileImageUrl: string | null;
}
```

**User 타입:**
```typescript
interface User {
  nickname: string;
  profileImageUrl: string | null;
}
```

### 🎨 구성 요소

**좌측 (Left):**
- 대시보드 제목 (ellipsis 처리)
- 왕관 아이콘 (소유자 표시)

**우측 (Right):**
- 관리 버튼
- 초대하기 버튼
- 구분선 (|)
- 초대된 멤버들 (최대 4개, 겹침 표시)
- +N (4명 초과 시)
- 내 프로필

### 📱 반응형

| 화면 크기 | 제목 | 버튼 | 멤버 표시 | 내 이름 |
|----------|------|------|-----------|---------|
| 데스크탑 (1025px~) | 20px | 아이콘 + 텍스트 | 최대 4개 | 표시 |
| 태블릿 (768px~1024px) | 18px | 아이콘 + 텍스트 | 최대 4개 | 표시 |
| 모바일 (~767px) | 16px | **텍스트만** | 최대 3개 | 숨김 |

### 💡 특징
- **멤버 칩 겹침**: `-12px` margin으로 겹쳐서 표시
- **프로필 이미지**: 없으면 닉네임 첫 글자 + 대시보드 색상
- **동적 개수**: 화면 크기에 따라 멤버 표시 개수 자동 조정

---

## DashboardGnb

### 📌 용도
대시보드 목록 페이지("내 대시보드")에서 사용하는 Gnb입니다.

<img width="1740" height="118" alt="스크린샷 2026-01-03 202944" src="https://github.com/user-attachments/assets/cdb46994-3f9a-4aa1-94a5-8f4ed635ac41" />


### 🎯 사용법

```tsx
import DashboardGnb from '@/components/Gnb/variants/DashboardGnb/DashboardGnb';

<DashboardGnb
  userNickname="공상우"
  dashboardColor="#5534DA"
  profileImageUrl={null}
  onManageClick={() => router.push('/dashboard/manage')}
  onInviteClick={() => setInviteModalOpen(true)}
/>
```

### 📋 Props

| Prop | Type | 필수 | 설명 |
|------|------|------|------|
| `userNickname` | `string` | ✅ | 사용자 닉네임 |
| `dashboardColor` | `string` | ✅ | 프로필 칩 배경색 (hex) |
| `profileImageUrl` | `string \| null` | ❌ | 프로필 이미지 URL |
| `onManageClick` | `() => void` | ❌ | 관리 버튼 클릭 |
| `onInviteClick` | `() => void` | ❌ | 초대하기 버튼 클릭 |

### 🎨 구성 요소

**좌측 (Left):**
- "내 대시보드" 텍스트 (고정)

**우측 (Right):**
- 관리 버튼
- 초대하기 버튼
- 구분선 (|)
- 프로필 칩 (이미지 or 색상 칩)
- 사용자 닉네임

### 📱 반응형

| 화면 크기 | 제목 | 버튼 | 닉네임 |
|----------|------|------|--------|
| 데스크탑 | 18px | 아이콘 + 텍스트 | 표시 |
| 태블릿 | 16px | 아이콘 + 텍스트 | 표시 |
| 모바일 | 14px | **텍스트만** | 숨김 |

---

## MyPageGnb

### 📌 용도
마이페이지("계정 관리")에서 사용하는 Gnb입니다.

<img width="1741" height="149" alt="스크린샷 2026-01-03 202855" src="https://github.com/user-attachments/assets/f146dc9c-2a77-4489-8e71-39b2112e4220" />


### 🎯 사용법

```tsx
import MyPageGnb from '@/components/Gnb/variants/MyPageGnb/MyPageGnb';

<MyPageGnb
  dashboardColor="#5534DA"
  members={[
    { id: 1, nickname: "홍길동", profileImageUrl: null }
  ]}
  currentUser={{ nickname: "공상우", profileImageUrl: null }}
  onManageClick={() => console.log('관리')}
  onInviteClick={() => console.log('초대')}
/>
```

### 📋 Props

| Prop | Type | 필수 | 설명 |
|------|------|------|------|
| `dashboardColor` | `string` | ✅ | 프로필 칩 배경색 (hex) |
| `members` | `Member[]` | ✅ | 초대된 멤버 목록 |
| `currentUser` | `User` | ✅ | 현재 사용자 정보 |
| `onManageClick` | `() => void` | ❌ | 관리 버튼 클릭 |
| `onInviteClick` | `() => void` | ❌ | 초대하기 버튼 클릭 |

### 🎨 구성 요소

**좌측 (Left):**
- "계정 관리" 텍스트 (고정)

**우측 (Right):**
- DashboardDetailGnb와 동일
- 관리 + 초대하기 + 멤버들 + 내 프로필

### 📱 반응형

DashboardDetailGnb와 동일한 반응형 규칙 적용

---

## LandingGnb

### 📌 용도
랜딩 페이지에서 사용하는 Gnb입니다.

<img width="1740" height="117" alt="스크린샷 2026-01-03 202914" src="https://github.com/user-attachments/assets/bc8e1f8f-a994-49b5-8210-9e472f4874e4" />


### 🎯 사용법

```tsx
import LandingGnb from '@/components/Gnb/variants/LandingGnb/LandingGnb';

<LandingGnb />
```

### 📋 Props

Props 없음 (정적 컴포넌트)

### 🎨 구성 요소

**좌측 (Left):**
- Taskify 로고
  - 데스크탑: main-logo.svg (긴 로고)
  - 모바일: logo-symbol.svg (심볼만)

**우측 (Right):**
- 로그인 링크
- 회원가입 링크

### 📱 반응형

| 화면 크기 | 로고 | 링크 |
|----------|------|------|
| 데스크탑 | 긴 로고 | 로그인 / 회원가입 |
| 태블릿 | 긴 로고 | 로그인 / 회원가입 |
| 모바일 | 심볼만 | 로그인 / 회원가입 |

---

## 🎨 Design System

모든 Gnb 컴포넌트는 `components/design.css`의 변수를 사용합니다.

### 주요 색상 변수:

```css
--white-ffffff: #FFFFFF;
--black-171717: #171717;
--black-333236: #333236;
--gray-787486: #787486;
--gray-d9d9d9: #D9D9D9;
--gray-eeeeee: #EEEEEE;
--gray-fafafa: #FAFAFA;
--violet-5534da: #5534DA;
```

### 폰트 변수:

```css
--font-pretendard: 'Pretendard', -apple-system, ...;
```

---

## 📂 파일 구조

```
src/components/Gnb/
├── Gnb.tsx                    # 기본 Gnb 컴포넌트
├── Gnb.module.css
└── variants/                  # 페이지별 변형
    ├── DashboardDetailGnb/
    │   ├── DashboardDetailGnb.tsx
    │   └── DashboardDetailGnb.module.css
    ├── DashboardGnb/
    │   ├── DashboardGnb.tsx
    │   └── DashboardGnb.module.css
    ├── LandingGnb/
    │   ├── LandingGnb.tsx
    │   └── LandingGnb.module.css
    └── MyPageGnb/
        ├── MyPageGnb.tsx
        └── MyPageGnb.module.css
```

**⚠️ 배럴 파일 없음**: 순환 참조 방지를 위해 전체 경로로 import

```tsx
// ✅ 올바른 사용
import Gnb from '@/components/Gnb/Gnb';
import DashboardDetailGnb from '@/components/Gnb/variants/DashboardDetailGnb/DashboardDetailGnb';

// ❌ 잘못된 사용 (index.ts 없음)
import Gnb from '@/components/Gnb';
import DashboardDetailGnb from '@/components/Gnb/variants/DashboardDetailGnb';
```

---

## 🧪 테스트

테스트 페이지 위치: `app/(test)/gnb/`

```bash
# 개발 서버 실행
npm run dev

# 브라우저에서 접속
http://localhost:3000/dashboard-detail-gnb
http://localhost:3000/dashboard-gnb
http://localhost:3000/mypage-gnb
```

---

## 💡 사용 가이드

### 1. 페이지별 Gnb 선택

| 페이지 | 사용할 Gnb |
|--------|-----------|
| 랜딩 페이지 (`/`) | LandingGnb |
| 대시보드 목록 (`/dashboard`) | DashboardGnb |
| 대시보드 상세 (`/dashboard/[id]`) | DashboardDetailGnb |
| 마이페이지 (`/mypage`) | MyPageGnb |

### 2. 프로필 이미지 처리

```tsx
// 이미지가 있을 때
profileImageUrl="https://example.com/profile.jpg"

// 이미지가 없을 때 → 닉네임 첫 글자 + 배경색
profileImageUrl={null}
dashboardColor="#5534DA"
```

### 3. 멤버 목록 처리

```tsx
// API 응답 그대로 전달
members={dashboardData.members}

// 멤버가 없을 때
members={[]}
```

---

## ❓ 자주 묻는 질문

### Q1. Gnb.Center는 언제 사용하나요?
A: 현재 프로젝트에서는 사용하지 않습니다. 필요 시 추가 가능합니다.

### Q2. 커스텀 Gnb를 만들고 싶어요
A: 기본 Gnb 컴포넌트를 사용하여 자유롭게 구성하세요:

```tsx
<Gnb>
  <Gnb.Left>
    <h1>커스텀 제목</h1>
  </Gnb.Left>
  <Gnb.Right>
    <button>커스텀 버튼</button>
  </Gnb.Right>
</Gnb>
```

### Q3. 반응형 breakpoint를 변경하고 싶어요
A: 각 variant의 module.css에서 `@media` 쿼리 수정:

```css
@media (max-width: 767px) {
  /* 모바일 스타일 */
}
```

### Q4. 멤버 표시 개수를 변경하고 싶어요
A: DashboardDetailGnb.tsx의 `maxDisplayMembers` 값 수정:

```typescript
// 현재: 데스크탑 4개, 모바일 3개
setMaxDisplayMembers(window.innerWidth <= 767 ? 3 : 4);

// 변경: 데스크탑 5개, 모바일 2개
setMaxDisplayMembers(window.innerWidth <= 767 ? 2 : 5);
```

---

## 📝 Changelog

### v1.0.0 (2026-01-03)
- Gnb, DashboardDetailGnb, DashboardGnb, MyPageGnb, LandingGnb 초기 구현
- Design System 변수 적용
- 반응형 디자인 적용
- Compound Component 패턴 적용
- 배럴 파일 제거 (순환 참조 방지)