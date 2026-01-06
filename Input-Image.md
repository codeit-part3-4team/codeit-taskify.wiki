
# ImageInput 컴포넌트

이미지 업로드 기능을 제공하는 Input 컴포넌트입니다. `input type="file"`을 커스텀하여 이미지 선택 및 미리보기 기능을 제공합니다.

## 컴포넌트

| 컴포넌트 | 설명 | 경로 |
|---------|------|------|
| ImageInput | 이미지 업로드 통합 컴포넌트 | `@/components/Input/domains/todo/ImageInput/ImageInput` |

> **참고**: 기존 `ImageInputDefault`, `ImageInputActive`, `ImageInputHover` 컴포넌트는 아이콘 이미지 표시용으로 남아있으며, 실제 업로드 기능은 `ImageInput` 컴포넌트를 사용합니다.

## Props

| Prop | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| label | string | - | Input 상단에 표시될 라벨 |
| onChange | (file: File \| null) => void | - | 이미지 변경 시 호출되는 콜백 |
| defaultImageUrl | string | - | 초기 이미지 URL (수정 모드에서 사용) |
| width | number | 76 | 컴포넌트 너비 (px) |
| height | number | 76 | 컴포넌트 높이 (px) |
| className | string | - | 추가 CSS 클래스 |

## 사용법

<img width="468" height="271" alt="image" src="https://github.com/user-attachments/assets/4b54e705-c65c-491d-833c-914da475ff1c" />


```tsx
import ImageInput from '@/components/Input/domains/todo/ImageInput/ImageInput';

// 기본 사용 (할 일 생성)
<ImageInput 
  label="이미지" 
  onChange={(file) => console.log(file)} 
/>

// 수정 모드 (기존 이미지가 있는 경우)
<ImageInput 
  label="이미지" 
  defaultImageUrl="/existing-image.jpg" 
  onChange={(file) => setImageFile(file)} 
/>

// 크기 커스텀
<ImageInput 
  label="이미지" 
  width={100} 
  height={100} 
  onChange={handleImageChange} 
/>
```

## 예시


```tsx
'use client';

import { useState } from 'react';
import ImageInput from '@/components/Input/domains/todo/ImageInput/ImageInput';

export default function Example() {
  const [imageFile, setImageFile] = useState<File | null>(null);

  const handleImageChange = (file: File | null) => {
    setImageFile(file);
    console.log('선택된 파일:', file);
  };

  return (
    <div style={{ display: 'flex', gap: '24px', alignItems: 'flex-end' }}>
      {/* 기본 상태 */}
      <ImageInput label="이미지" onChange={handleImageChange} />
      
      {/* 수정 모드 (기존 이미지 있음) */}
      <ImageInput 
        label="이미지" 
        defaultImageUrl="/images/input/input-image-active.svg" 
        onChange={handleImageChange} 
      />
    </div>
  );
}
```

## 동작 방식

1. **기본 상태**: + 버튼이 표시됨
2. **클릭 시**: 파일 선택 창이 열림
3. **이미지 선택 후**: 선택한 이미지 미리보기 표시
4. **호버 시**: 편집 아이콘 오버레이 표시 (이미지가 있는 경우)
