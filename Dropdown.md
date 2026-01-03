# Dropdown Manager

## 용도
모달/폼에서 **담당자를 이름으로 검색해서 선택**하는 입력형 드롭다운 컴포넌트이다.

<img width="249" height="80" alt="스크린샷 2026-01-03 오후 9 41 04" src="https://github.com/user-attachments/assets/97160ae4-ee3c-492c-b82d-25b58fd90b55" />
<img width="267" height="198" alt="스크린샷 2026-01-03 오후 9 41 09" src="https://github.com/user-attachments/assets/9b12bea8-7f60-4db2-9475-fbb92cc80ec8" />

---

## Props

| Prop | Type | 필수 | 기본값 | 설명 |
|---|---|:---:|---|---|
| `managers` | `Manager[]` | ✅ | - | 선택 가능한 담당자 목록 (더미 / API 결과) |
| `value` | `Manager \| null` |  | - | 현재 선택된 담당자 |
| `onChange` | `(next: Manager \| null) => void` | ✅ | - | 담당자 선택 변경 핸들러 |
| `placeholder` | `string` |  | `"이름을 입력해 주세요"` | 선택값이 없을 때 input에 표시되는 안내 문구 |
| `disabled` | `boolean` |  | `false` | 비활성화 여부 |

```ts
export type Manager = {
  id: string;
  name: string;
};
```

---

## 디자인 스펙

### 크기
- **Control (입력 박스)**: `217 × 48`
- **Dropdown Panel**: `width 217 고정 / height auto`
- **Row (항목)**: `height 48`

### 스타일
- `border-radius: 6px`
- `padding: 0 14px`
- **Focused 상태**: `border-color: --violet-5534da` + outline shadow
- **Placeholder 색상**: `--gray-9fa6b2`

### 아바타
- **Size**: `26 × 26`
- **배경색**: `id` 기반 `green / orange` 2톤
- **텍스트**: 이름 첫 글자 (현재 구현)

---

## 사용 예시
```ts
"use client";

import { useState } from "react";
import ManagerSelect, { Manager } from "@/components/Dropdown/dropdown-manager/dropdownmanager";

const MANAGERS: Manager[] = [
  { id: "1", name: "배유철" },
  { id: "2", name: "배동석" },
];

export default function Example() {
  const [manager, setManager] = useState<Manager | null>(null);

  return (
    <ManagerSelect
      managers={MANAGERS}
      value={manager}
      onChange={setManager}
      placeholder="이름을 입력해 주세요"
    />
  );
}
```
---
## 주요 특징

- ✅ **input 기반 검색** (부분 포함 검색)
- ✅ **바깥 클릭 / `Esc` 키**로 드롭다운 닫힘
- ✅ **선택된 항목 체크 표시** (`aria-selected`)
- ✅ **접근성 고려**
  - `role="combobox"`
  - `aria-expanded`
  - `aria-controls`
- ✅ **API 연동 대비**
  - `managers`만 서버 결과로 교체하면 구조 유지 가능

---

# Dropdown Menu

## 용도
수정하기 / 삭제하기와 같은 **간단한 액션을 제공하는 메뉴형 드롭다운 컴포넌트**이다.  
아이콘 버튼(`•••`) 클릭 시 메뉴가 열리며, 항목 선택 후 자동으로 닫힌다.

<img width="128" height="166" alt="스크린샷 2026-01-03 오후 9 53 55" src="https://github.com/user-attachments/assets/58f9fcb8-0c62-4f9c-b1c2-31cb4890439d" />

---

## Props

| Prop | Type | 필수 | 기본값 | 설명 |
|---|---|:---:|---|---|
| `items` | `DropdownItem[]` | ✅ | - | 메뉴에 표시할 항목 목록 |
| `onSelect` | `(item: DropdownItem) => void` |  | - | 항목 클릭 시 호출되는 핸들러 |
| `highlightedId` | `string` |  | - | 기본 강조 표시할 항목 id |
| `triggerLabel` | `string` |  | `"dropdown"` | 트리거 버튼에 표시될 텍스트 |
| `align` | `"left" \| "right"` |  | `"left"` | 메뉴 정렬 방향 |

```ts
export type DropdownItem = {
  id: string;
  label: string;
  variant?: "default" | "danger";
};
```

---

## 디자인 스펙

### 크기
- **Menu 전체**: `93 × 82`
- **Items Wrap**: `81 × 68`
- **Item (항목)**: `81 × 32`

### 스타일
- `border-radius: 6px`
- **Menu padding**: `7px 6px`
- **Item hover**: `--gray-fafafa`
- **Highlighted item**
  - background: `--violet-8p`
  - text color: `--violet-5534da`

### Danger 항목
- `variant="danger"` 지정 시
- hover 상태에서 붉은 배경 강조  
  (`rgba(214, 23, 58, 0.08)`)

---

## 사용 예시

```ts
"use client";

import DropdownMenu, { DropdownItem } from
  "@/components/Dropdown/dropdown-menu/dropdownmenu";

export default function DropdownMenuTest() {
  const items: DropdownItem[] = [
    { id: "edit", label: "수정하기" },
    { id: "delete", label: "삭제하기", variant: "danger" },
  ];

  return (
    <div style={{ padding: 40 }}>
      <DropdownMenu
        items={items}
        highlightedId="edit"
        triggerLabel="•••"
        align="left"
        onSelect={(item) => {
          console.log("selected:", item);
          alert(`${item.label} 클릭`);
        }}
      />
    </div>
  );
}
```

---

## 주요 특징

- ✅ **클릭 시 열리고, 선택 시 자동 닫힘**
- ✅ **바깥 클릭 / `Esc` 키**로 드롭다운 닫힘
- ✅ **기본 강조 항목**(`highlightedId`) 지원
- ✅ **위험 액션**(`variant="danger"`) 시각적 분리
- ✅ **메뉴 좌 / 우 정렬**(`align`) 지원
- ✅ **접근성 고려**
  - `aria-haspopup="menu"`
  - `aria-expanded`
  - `role="menu"`, `role="menuitem"`

---

# Dropdown Progress

## 용도
작업의 **진행 상태(To Do / On Progress / Done)**를 선택하는 드롭다운 컴포넌트이다.  
현재 상태를 chip 형태로 표시하며, 클릭 시 버튼 **아래 방향으로 상태 목록이 펼쳐진다**.

<img width="260" height="241" alt="스크린샷 2026-01-03 오후 9 54 27" src="https://github.com/user-attachments/assets/bd9cc28e-66b3-4531-95e7-b657abec23a4" />

---

## Props

| Prop | Type | 필수 | 기본값 | 설명 |
|---|---|:---:|---|---|
| `value` | `ProgressValue` | ✅ | - | 현재 선택된 진행 상태 |
| `options` | `ProgressOption[]` |  | 기본 옵션 | 선택 가능한 상태 목록 |
| `onChange` | `(next: ProgressValue) => void` | ✅ | - | 상태 변경 시 호출 |
| `disabled` | `boolean` |  | `false` | 비활성화 여부 |

```ts
export type ProgressValue = "todo" | "inprogress" | "done";

export type ProgressOption = {
  value: ProgressValue;
  label: string;
};
```

---

## 기본 옵션

```ts
const DEFAULT_OPTIONS = [
  { value: "todo", label: "To Do" },
  { value: "inprogress", label: "On Progress" },
  { value: "done", label: "Done" },
];
```

---

## 디자인 스펙

### 크기
- **Control (닫힌 버튼)**: `217 × 48`
- **Dropdown Panel**: `width 217 고정 / height 144`
- **Row (항목)**: `height 48`
- **Chip**
  - height: `32`
  - width: 텍스트 길이에 따라 자동

### 스타일
- `border-radius: 6px`
- `padding: 0 14px`
- **Open 상태**
  - `border-color: --violet-5534da`
  - outline shadow 적용
- **Row hover**: `--gray-fafafa`

### Chip
- background: `--violet-8p`
- text color: `--violet-5534da`
- dot
  - size: `6 × 6`
  - color: `--violet-5534da`

---

## 사용 예시

```ts
"use client";

import { useState } from "react";
import DropdownProgress, { ProgressValue } from
  "@/components/Dropdown/dropdown-progress/dropdownprogress";

export default function Page() {
  const [value, setValue] = useState<ProgressValue>("todo");

  return (
    <div style={{ padding: 40 }}>
      <DropdownProgress
        value={value}
        onChange={setValue}
      />
    </div>
  );
}
```

---

## 주요 특징

- ✅ **현재 상태를 chip 형태로 명확하게 표시**
- ✅ **버튼 클릭 시 하단으로 상태 목록 표시** (겹치지 않음)
- ✅ **선택된 상태 체크 표시** (`aria-selected`)
- ✅ **바깥 클릭 / `Esc` 키**로 드롭다운 닫힘
- ✅ **비활성화 상태 지원** (`disabled`)
- ✅ **접근성 고려**
  - `aria-haspopup="listbox"`
  - `aria-expanded`
  - `role="listbox"`, `role="option"`





