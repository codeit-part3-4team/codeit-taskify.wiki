

## ImageInput 컴포넌트

이미지 업로드 인풋에 사용되는 아이콘 컴포넌트입니다.

### 컴포넌트 종류

| 컴포넌트 | 설명 | 경로 |
|---------|------|------|
| `ImageInputDefault` | 기본 상태 (+ 아이콘) | `@/components/Input/domains/todo/ImageInput/ImageInputDefault` |
| `ImageInputActive` | 이미지 업로드 완료 상태 | `@/components/Input/domains/todo/ImageInput/ImageInputActive` |
| `ImageInputHover` | 호버 상태 (편집 아이콘) | `@/components/Input/domains/todo/ImageInput/ImageInputHover` |

### Props

| Prop | 타입 | 기본값 | 설명 |
|------|------|--------|------|
| `width` | `number` | `76` | 이미지 너비 (px) |
| `height` | `number` | `76` | 이미지 높이 (px) |
| `className` | `string` | - | 추가 CSS 클래스 |

### 사용법


```tsx
import ImageInputDefault from '@/components/Input/domains/todo/ImageInput/ImageInputDefault';
import ImageInputActive from '@/components/Input/domains/todo/ImageInput/ImageInputActive';
import ImageInputHover from '@/components/Input/domains/todo/ImageInput/ImageInputHover';

// 기본 사용 (76x76)
<ImageInputDefault />

// 크기 조절
<ImageInputDefault width={100} height={100} />

// className 적용
<ImageInputActive width={120} height={120} className="rounded-lg" />
```

### 예시

<img width="278" height="139" alt="스크린샷 2026-01-04 오후 3 25 08" src="https://github.com/user-attachments/assets/70036d6c-8ed6-4b59-9eb5-e1e85a42cfa6" />


```tsx
export default function Example() {
  return (
    <div style={{ display: 'flex', gap: '16px' }}>
      <ImageInputDefault />
      <ImageInputActive width={100} height={100} />
      <ImageInputHover width={50} height={50} />
    </div>
  );
}
```