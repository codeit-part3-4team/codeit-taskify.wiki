# Chip 컴포넌트

> 다양한 용도의 Chip 컴포넌트 모음입니다.

## 📦 컴포넌트 목록

- [ColorChip](#colorchip) - 대시보드 색상 선택
- [AddChip](#addchip) - 추가 버튼에 사용 됩니다.
- [CountChip](#countchip) - 할 일 개수 표시
- [StatusChip](#statuschip) - 상태 표시, 즉 컬럼 제목이 됩니다.
- [TagChip](#tagchip) - 태그 표시

---

## ColorChip

### 📌 용도
- 대시보드 색상 선택 (생성/수정 모달)
- SideMenu에서 대시보드 색상 표시

### 🎨 크기
- `small`: 8px (SideMenu용)
- `medium`: 30px (대시보드 수정 모달용)
- `custom`: 사용자 지정 크기

<img width="740" height="1063" alt="스크린샷 2026-01-03 180002" src="https://github.com/user-attachments/assets/17f72bb2-4308-463b-8529-210b4e7058bf" />


### 🎯 사용법
```tsx
import { ColorChip, DASHBOARD_COLORS } from '@/components/Chip/ColorChip';

// 1. SideMenu - 작은 크기 (표시만)
<ColorChip color="#7AC555" size="small" />

// 2. 대시보드 수정 - 선택 가능
{DASHBOARD_COLORS.map((color) => (
  <ColorChip
    key={color}
    color={color}
    size="medium"
    selected={selectedColor === color}
    onClick={() => setSelectedColor(color)}
  />
))}

// 3. 커스텀 크기
<ColorChip color="#7AC555" size="custom" customSize={40} />
```

### 📋 Props

| Prop | Type | Default | 필수 | 설명 |
|------|------|---------|------|------|
| `color` | `string` | - | ✅ | Chip 색상 (hex) |
| `size` | `'small' \| 'medium' \| 'custom'` | `'medium'` | ❌ | Chip 크기 |
| `customSize` | `number` | - | ❌ | size가 'custom'일 때 크기 (px) |
| `selected` | `boolean` | `false` | ❌ | 선택 상태 (체크 표시) |
| `onClick` | `() => void` | - | ❌ | 클릭 핸들러 |
| `className` | `string` | `''` | ❌ | 추가 CSS 클래스 |

### 🎨 색상 팔레트
```tsx
export const DASHBOARD_COLORS = [
  '#7AC555',  // green
  '#760DDE',  // purple
  '#FFA500',  // orange
  '#76A5EA',  // blue
  '#E876EA',  // pink
];
```

### 💡 팁
- `onClick`이 없으면 클릭 불가능 (표시만)
- `selected={true}`일 때 체크 아이콘 표시
- `size="custom"` 사용 시 `customSize` 필수

---

## AddChip

### 📌 용도
- 추가 버튼에 사용 됩니다.

### 🎨 크기
- `small`: 20px × 20px
- `large`: 22px × 22px

<img width="634" height="213" alt="스크린샷 2026-01-03 180121" src="https://github.com/user-attachments/assets/fe01a43b-c355-471b-bc57-3b49fe02a2ea" />


### 🎯 사용법
```tsx
import { AddChip } from '@/components/Chip/AddChip';

// 1. 기본 (large)
<AddChip onClick={() => handleAddTask('todo')} />

// 2. Small
<AddChip size="small" onClick={() => handleAddTask('progress')} />

// 3. Disabled
<AddChip onClick={() => {}} disabled={true} />
```

### 📋 Props

| Prop | Type | Default | 필수 | 설명 |
|------|------|---------|------|------|
| `size` | `'small' \| 'large'` | `'large'` | ❌ | Chip 크기 |
| `onClick` | `() => void` | - | ✅ | 클릭 핸들러 |
| `disabled` | `boolean` | `false` | ❌ | 비활성화 여부 |
| `className` | `string` | `''` | ❌ | 추가 CSS 클래스 |

### 🎨 디자인
- **배경**: `#F1EFFD` (연보라)
- **테두리**: `#5534DA` (보라)
- **아이콘**: `#5534DA` (보라 +)
- **border-radius**: 4px

### 💡 팁
- hover 효과 없음 (커서만 pointer)
- active 시 살짝 작아짐 (scale 0.95)

---

## CountChip

### 📌 용도
- 컬럼별 할 일 개수 표시
- "To Do 3", "On Progress 2" 등

<img width="670" height="215" alt="스크린샷 2026-01-03 180238" src="https://github.com/user-attachments/assets/b938f290-7eef-4aa4-a2f3-88e0ece7f82a" />


### 🎯 사용법
```tsx
import { CountChip } from '@/components/Chip/CountChip';

// 1. 고정 숫자
<CountChip count={3} />

// 2. 동적 개수 (배열 길이)
<CountChip count={todoList.length} />

// 3. 계산된 값
<CountChip count={tasks.filter(t => t.status === 'todo').length} />
```

### 📋 Props

| Prop | Type | Default | 필수 | 설명 |
|------|------|---------|------|------|
| `count` | `number` | - | ✅ | 표시할 숫자 |
| `className` | `string` | `''` | ❌ | 추가 CSS 클래스 |

### 🎨 디자인
- **크기**: 가변 너비 (최소 20px), 높이 20px
- **배경**: `#EEEEEE` (회색)
- **텍스트**: `#787486` (회색), 12px
- **padding**: 0 6px
- **border-radius**: 4px

### 💡 팁
- 클릭 불가능 (표시만)
- 숫자가 길어지면 자동으로 너비 증가
- 0도 표시 가능

---

## StatusChip

### 📌 용도
- 할 일의 상태 표시
- To Do, On Progress, Done 등 컬럼명 표시


<img width="798" height="191" alt="스크린샷 2026-01-03 180309" src="https://github.com/user-attachments/assets/59d949d9-9a3d-495b-96dd-08eb0155d46e" />

### 🎯 사용법
```tsx
import { StatusChip } from '@/components/Chip/StatusChip';

// 1. 기본 상태
<StatusChip label="To Do" />
<StatusChip label="On Progress" />
<StatusChip label="Done" />

// 2. 사용자 추가 컬럼
<StatusChip label="real" />
<StatusChip label="테스트 중" />

// 3. 동적 데이터
<StatusChip label={column.name} />
```

### 📋 Props

| Prop | Type | Default | 필수 | 설명 |
|------|------|---------|------|------|
| `label` | `string` | - | ✅ | 상태 라벨 (동적) |
| `className` | `string` | `''` | ❌ | 추가 CSS 클래스 |

### 🎨 디자인
- **배경**: `#F1EFFD` (연보라)
- **도트**: `#5534DA` (보라, 6px 원)
- **텍스트**: `#5534DA` (보라), 12px
- **padding**: 4px 10px
- **border-radius**: 16px
- **도트-텍스트 간격**: 6px

### 💡 팁
- 어떤 텍스트든 표시 가능 (동적)
- 모든 상태가 보라색 계열로 통일
- 왼쪽 도트로 시각적 구분

---

## TagChip

### 📌 용도
- 할 일의 태그 표시
- 할 일 수정/생성 모달에서 태그 입력

### 🎨 색상 자동 할당
**해시 기반 알고리즘**: 같은 태그는 항상 같은 색
```tsx
"프로젝트" → 항상 주황색
"백엔드" → 항상 분홍색
"프론트엔드" → 항상 파란색
```

<img width="1682" height="1023" alt="스크린샷 2026-01-03 180348" src="https://github.com/user-attachments/assets/564cc71f-c051-4459-948c-f4677732f5bc" />


### 🎯 사용법
```tsx
import { TagChip, TAG_COLORS } from '@/components/Chip/TagChip';

// 1. 자동 색상 (해시 기반)
<TagChip label="프로젝트" />
<TagChip label="백엔드" />

// 2. 직접 색상 지정
<TagChip 
  label="프로젝트" 
  color={{ bg: '#F9EEE3', text: '#D58D49' }}
/>

// 3. 삭제 가능
<TagChip 
  label="프로젝트" 
  onDelete={() => handleDeleteTag('프로젝트')}
/>

// 4. 동적 태그 리스트
{tags.map(tag => (
  <TagChip 
    key={tag}
    label={tag}
    onDelete={() => handleDelete(tag)}
  />
))}
```

### 📋 Props

| Prop | Type | Default | 필수 | 설명 |
|------|------|---------|------|------|
| `label` | `string` | - | ✅ | 태그 라벨 |
| `color` | `{ bg: string; text: string }` | 자동 할당 | ❌ | 직접 색상 지정 |
| `onDelete` | `() => void` | - | ❌ | 삭제 버튼 핸들러 |
| `className` | `string` | `''` | ❌ | 추가 CSS 클래스 |

### 🎨 색상 팔레트 (8가지)
```tsx
export const TAG_COLORS = [
  { bg: '#F9EEE3', text: '#D58D49' },  // 주황
  { bg: '#E7F7DB', text: '#86D549' },  // 초록
  { bg: '#F7DBF0', text: '#D549B6' },  // 분홍
  { bg: '#DBE6F7', text: '#4981D5' },  // 파랑
  { bg: '#F1EFFD', text: '#9F8CEB' },  // 보라
  { bg: '#DBF7F0', text: '#49D5B6' },  // 민트
  { bg: '#FFE8E8', text: '#FF6B6B' },  // 복숭아
  { bg: '#FFF5D9', text: '#E5B800' },  // 노랑
];
```

### 🎨 디자인
- **크기**: 가변 너비, 높이 자동
- **padding**: 4px 6px
- **border-radius**: 4px
- **폰트**: 12px, weight 400

### 💡 해시 알고리즘 동작 방식
```typescript
// 1. 문자열 → 숫자 해시값 변환
"프로젝트" → 123456

// 2. 해시값 % 8 → 0~7 인덱스
123456 % 8 = 0

// 3. TAG_COLORS[0] 반환
{ bg: '#F9EEE3', text: '#D58D49' }
```

**특징:**
- ✅ 같은 태그 = 항상 같은 색
- ✅ 모든 사용자에게 동일
- ✅ 새로고침해도 동일
- ✅ 8가지 색상 순환

### 💡 팁
- `onDelete`가 있으면 ×(닫기) 버튼 표시
- `color` 미지정 시 자동으로 색상 할당
- 어떤 텍스트든 입력 가능 (동적)

---

## 🎨 Design System 변수

모든 Chip 컴포넌트는 `components/design.css`의 변수를 사용합니다:
```css
/* 주요 색상 */
--violet-5534da: #5534DA;  /* 보라 */
--violet-8p: #F1EFFD;      /* 연보라 */
--gray-787486: #787486;    /* 회색 */
--gray-d9d9d9: #D9D9D9;    /* 연회색 */
--gray-eeeeee: #EEEEEE;    /* 매우 연한 회색 */
--white-ffffff: #FFFFFF;   /* 흰색 */
```

---

## 📂 파일 구조
```
src/components/Chip/
├── ColorChip.tsx
├── ColorChip.module.css
├── AddChip.tsx
├── AddChip.module.css
├── CountChip.tsx
├── CountChip.module.css
├── StatusChip.tsx
├── StatusChip.module.css
├── TagChip.tsx
└── TagChip.module.css
```

**배럴 파일 없음**: 순환 참조 방지를 위해 직접 import
```tsx
// ✅ 올바른 사용
import { ColorChip } from '@/components/Chip/ColorChip';
import { AddChip } from '@/components/Chip/AddChip';

// ❌ 잘못된 사용 (index.ts 없음)
import { ColorChip, AddChip } from '@/components/Chip';
```

---

## 🧪 테스트

테스트 페이지: `app/(test)/chip-test/page.tsx`
```bash
# 개발 서버 실행
npm run dev

# 브라우저에서 접속
http://localhost:3000/chip-test
```

**테스트 항목:**
- ColorChip: 크기, 선택, 색상
- AddChip: 크기, hover/active
- CountChip: 숫자 표시, 가변 너비
- StatusChip: 도트, 텍스트
- TagChip: 색상 일관성, 삭제 기능

---

## ❓ 자주 묻는 질문

### Q1. TagChip 색상을 고정하고 싶어요
```tsx
<TagChip 
  label="프로젝트" 
  color={{ bg: '#F9EEE3', text: '#D58D49' }}
/>
```

### Q2. ColorChip 체크 아이콘이 안 보여요
- `selected={true}` 확인
- `/public/icons/ic-checked.svg` 파일 확인

### Q3. AddChip hover 효과가 없어요
- 의도된 동작입니다 (hover 시 커서만 pointer)

### Q4. CountChip을 클릭 가능하게 하고 싶어요
- CountChip은 표시 전용입니다
- 클릭이 필요하면 `<button>` 태그로 감싸세요

### Q5. StatusChip 색상을 바꾸고 싶어요
- 현재는 보라색 계열로 고정
- 필요시 props 추가 가능

---

## 📝 Changelog

### v1.0.0 (2026-01-03)
- ColorChip, AddChip, CountChip, StatusChip, TagChip 초기 구현
- Design System 변수 적용
- 테스트 페이지 추가