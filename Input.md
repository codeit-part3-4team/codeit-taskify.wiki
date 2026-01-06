# Taskify Input 컴포넌트 가이드

## 개요

Taskify 프로젝트에는 5가지 Input 컴포넌트가 있으며, 각각 특정 용도에 최적화되어 있습니다.


## 1. LoginInput (로그인/회원가입 전용)
<img width="639" height="925" alt="image" src="https://github.com/user-attachments/assets/fa51df8e-67d1-4886-a203-4a5f03f87b6c" />
<img width="575" height="306" alt="image" src="https://github.com/user-attachments/assets/7dcf7e2d-1288-4bd7-8d7e-fb5e356fecb6" />


### 용도
로그인 및 회원가입 페이지에서 사용자 인증 정보를 입력받는 컴포넌트

### Props

| Prop | Type | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `label` | `string` | ✅ | - | Input 상단 라벨 텍스트 |
| `type` | `'text' \| 'email' \| 'password'` | ❌ | `'text'` | Input 타입 |
| `error` | `string` | ❌ | - | 에러 메시지 (표시 시 빨간 테두리) |
| `value` | `string` | ❌ | - | Input 값 |
| `onChange` | `function` | ❌ | - | 값 변경 핸들러 |
| 기타 | `InputHTMLAttributes` | ❌ | - | 모든 HTML input 속성 지원 |

### 디자인 스펙

**크기**
- width: 100% (min-width: 280px, max-width: 520px)
- height: 50px
- 모바일(743px 이하): max-width 351px

**라벨**
- 폰트: Pretendard Regular 16px, line-height 26px
- 라벨 ↔ Input 간격: 8px

**Input 필드**
- border-radius: 8px
- padding: 15px 16px

**비밀번호 타입**
- 눈 아이콘: 24×24px
- 우측 13px 위치
- 클릭 시 비밀번호 표시/숨김 토글

**에러 상태**
- 에러 메시지: Input 하단 8px 간격
- 폰트: Pretendard Regular 14px, line-height 24px

### 사용 예시

```tsx
// 기본 사용
<LoginInput
  label="이메일"
  type="email"
  placeholder="이메일을 입력해 주세요"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>

// 비밀번호 (눈 아이콘 자동 표시)
<LoginInput
  label="비밀번호"
  type="password"
  placeholder="비밀번호를 입력해 주세요"
  value={password}
  onChange={(e) => setPassword(e.target.value)}
/>

// 에러 상태
<LoginInput
  label="이메일"
  type="email"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  onBlur={validateEmail}
  error={emailError}
/>

// 검증 로직 예시
const validateEmail = () => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(email)) {
    setEmailError('이메일 형식으로 작성해 주세요.');
  } else {
    setEmailError('');
  }
};
```

### 주요 특징
- ✅ 비밀번호 표시/숨김 기능 내장
- ✅ 에러 상태 시각적 표시
- ✅ 반응형 width 자동 조정
- ✅ forwardRef 지원

---

## 2. TextInput (제목/설명 입력용)
<img width="580" height="285" alt="image" src="https://github.com/user-attachments/assets/2e806d38-4a67-4191-8694-7a6ee15851fb" />


### 용도
할 일 카드, 모달 등에서 제목이나 짧은 텍스트를 입력받는 컴포넌트

### Props

| Prop | Type | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `label` | `string` | ✅ | - | Input 상단 라벨 텍스트 |
| `required` | `boolean` | ❌ | `false` | 필수 입력 여부 (라벨 옆 * 표시) |
| `value` | `string` | ❌ | - | Input 값 |
| `onChange` | `function` | ❌ | - | 값 변경 핸들러 |
| 기타 | `InputHTMLAttributes` | ❌ | - | 모든 HTML input 속성 지원 |

### 디자인 스펙

**크기**
- width: 100%
- height: 50px

**라벨**
- 폰트: Pretendard Medium 18px, line-height 26px
- 필수 표시(*): 좌측 4px 간격
- 라벨 ↔ Input 간격: 10px

**Input 필드**
- border-radius: 8px
- padding: 15px 16px

### 사용 예시

```tsx
// 기본 사용
<TextInput
  label="제목"
  placeholder="제목을 입력해 주세요"
  value={title}
  onChange={(e) => setTitle(e.target.value)}
/>

// 필수 입력 (라벨 옆에 보라색 * 표시)
<TextInput
  label="제목"
  required
  placeholder="제목을 입력해 주세요"
  value={title}
  onChange={(e) => setTitle(e.target.value)}
/>

// 할 일 카드 모달에서 사용
<form onSubmit={handleSubmit}>
  <TextInput
    label="제목"
    required
    placeholder="제목을 입력해 주세요"
    value={title}
    onChange={(e) => setTitle(e.target.value)}
  />
  {/* 다른 필드들... */}
</form>
```

### 주요 특징
- ✅ 필수 입력 시각적 표시 (*)
- ✅ width 100% (부모 컨테이너 크기에 맞춤)
- ✅ forwardRef 지원
- ✅ 간결한 디자인

---

## 3. DateInput (마감일 입력용)
<img width="406" height="369" alt="image" src="https://github.com/user-attachments/assets/fe1516db-e85e-486d-9961-8402e86adc30" />



### 용도
할 일 카드의 마감일을 선택하는 컴포넌트

### Props 테이블 (수정)

| Prop | Type | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| label | string | ✅ | - | Input 상단 라벨 텍스트 |
| **includeTime** | **boolean** | ❌ | **false** | **시간 포함 여부 (true: 날짜+시간, false: 날짜만)** |
| value | string | ❌ | - | 날짜 값 (YYYY-MM-DD 또는 **YYYY-MM-DD HH:MM**) |
| onChange | function | ❌ | - | 값 변경 핸들러 **(e, formattedValue?) => void** |
| 기타 | InputHTMLAttributes | ❌ | - | HTML input 속성 지원 (type 제외) |

### 사용 예시 (수정)

```tsx
// 날짜만 입력
<DateInput
  label="마감일"
  placeholder="날짜를 입력해 주세요"
  value={dueDate}
  onChange={(e) => setDueDate(e.target.value)}
/>

// 날짜 + 시간 입력 (API 형식 자동 변환)
<DateInput
  label="마감일"
  includeTime
  value={dueDate}
  onChange={(e, formattedValue) => setDueDate(formattedValue || e.target.value)}
/>

// 날짜 형식
console.log(dueDate); // "2025-12-31" (날짜만)
console.log(dueDate); // "2025-12-31 14:30" (날짜+시간, API 형식)
```


### 주요 특징 (수정)

✅ 캘린더 아이콘 자동 표시  
✅ 값 유무에 따라 아이콘 색상 자동 변경  
✅ 브라우저 기본 날짜 선택기 사용  
✅ **`includeTime` 옵션으로 시간 입력 지원**  
✅ **API 형식 (YYYY-MM-DD HH:MM) 자동 변환**  
✅ forwardRef 지원

---

## 4. TagInput (태그 입력용)
<img width="564" height="327" alt="image" src="https://github.com/user-attachments/assets/dd76690f-c2f1-4b38-b855-860e1acdb4cf" />


### 용도
할 일 카드에 태그를 추가하고 관리하는 컴포넌트

### Props

| Prop | Type | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `label` | `string` | ✅ | - | Input 상단 라벨 텍스트 |
| `placeholder` | `string` | ❌ | - | placeholder 텍스트 |
| `tags` | `string[]` | ✅ | - | 현재 태그 배열 |
| `onTagsChange` | `(tags: string[]) => void` | ✅ | - | 태그 변경 핸들러 |
| `className` | `string` | ❌ | - | 추가 CSS 클래스 |

### 디자인 스펙

**크기**
- width: 100%
- height: 50px

**라벨**
- 폰트: Pretendard Medium 18px, line-height 26px
- 라벨 ↔ Input 간격: 10px

**Input 필드**
- border-radius: 8px
- padding: 15px 16px

**태그 배지**
- border-radius: 6px
- padding: 6px 12px
- 폰트: Pretendard Regular 14px, line-height 20px
- 태그 간 간격: 8px
- Input ↔ 태그 목록 간격: 12px

### 사용 예시

```tsx
// 기본 사용
const [tags, setTags] = useState<string[]>([]);

<TagInput
  label="태그"
  placeholder="입력 후 Enter"
  tags={tags}
  onTagsChange={setTags}
/>

// Enter로 태그 추가
// 사용자가 "프로젝트" 입력 후 Enter → tags: ["프로젝트"]
// "일반" 입력 후 Enter → tags: ["프로젝트", "일반"]

// 중복 태그 자동 방지
// "프로젝트" 다시 입력 후 Enter → tags: ["프로젝트", "일반"] (변화 없음)

// 초기값 설정
<TagInput
  label="태그"
  placeholder="입력 후 Enter"
  tags={["긴급", "중요"]}
  onTagsChange={setTags}
/>
```

### 주요 특징
- ✅ Enter 키로 태그 추가
- ✅ 중복 태그 자동 방지
- ✅ 태그 배지 자동 표시
- ✅ 공백 제거 자동 처리
- ✅ ref.focus() 메서드 지원

현재는 주황색 태그만 생성되지만, 추후 chip 컴포넌트가 만들어지면 그거 기반으로 생성되게 수정할 계획입니다.
---

## 5. CommentInput (댓글 입력용)
<img width="517" height="664" alt="image" src="https://github.com/user-attachments/assets/3d5f6f23-42ec-46e4-99fa-2232041cd60b" />


### 용도
할 일 카드나 상세 페이지에서 댓글을 작성하는 컴포넌트

### Props

| Prop | Type | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| `size` | `'large' \| 'small'` | ✅ | - | 입력창 크기 |
| `onSubmit` | `() => void` | ❌ | - | 입력 버튼 클릭 핸들러 |
| `value` | `string` | ❌ | - | Textarea 값 |
| `onChange` | `function` | ❌ | - | 값 변경 핸들러 |
| 기타 | `TextareaHTMLAttributes` | ❌ | - | HTML textarea 속성 지원 |

### 디자인 스펙

#### Large 사이즈
**Textarea**
- width: 450px
- height: 110px
- padding: 16px
- border-radius: 6px
- placeholder 폰트: Pretendard Regular 14px, line-height 24px

**라벨 "댓글"**
- 폰트: Pretendard Medium 16px, line-height 26px
- 라벨 ↔ Textarea 간격: 10px

**입력 버튼**
- width: 83px
- height: 32px
- 위치: 우측 하단 (right: 16px, bottom: 24px)
- 폰트: Pretendard Medium 12px, line-height 18px
- border-radius: 4px

#### Small 사이즈
**Textarea**
- width: 287px
- height: 70px
- padding: 12px
- placeholder 폰트: Pretendard Regular 12px, line-height 18px

**라벨 "댓글"**
- 폰트: Pretendard Medium 14px, line-height 24px

**입력 버튼**
- width: 84px
- height: 28px
- 위치: 우측 하단 (right: 12px, bottom: 20px)

### 사용 예시

```tsx
// Large 사이즈
const [comment, setComment] = useState('');

<CommentInput
  size="large"
  value={comment}
  onChange={(e) => setComment(e.target.value)}
  onSubmit={() => {
    console.log('댓글 제출:', comment);
    // API 호출
    submitComment(comment);
    // 초기화
    setComment('');
  }}
/>

// Small 사이즈
<CommentInput
  size="small"
  value={comment}
  onChange={(e) => setComment(e.target.value)}
  onSubmit={handleCommentSubmit}
/>

// 할 일 카드 상세 페이지에서 사용
const handleCommentSubmit = async () => {
  if (!comment.trim()) return;
  
  try {
    await api.addComment(cardId, comment);
    setComment('');
    // 댓글 목록 새로고침
    fetchComments();
  } catch (error) {
    console.error('댓글 추가 실패:', error);
  }
};
```

### 주요 특징
- ✅ Textarea 사용 (여러 줄 입력)
- ✅ 입력 버튼 내장
- ✅ Large/Small 2가지 크기
- ✅ 버튼 위치 자동 조정
- ✅ forwardRef 지원

---

## 공통 사항

### 폰트

- **Font Family**: Pretendard
- **Font Weights**:
  - 400 (Regular): placeholder, 일반 텍스트
  - 500 (Medium): 라벨, 버튼

### 공통 기능
- ✅ 모든 컴포넌트 forwardRef 지원
- ✅ focus 시 보라색 테두리
- ✅ placeholder 자동 처리
- ✅ className props로 추가 스타일링 가능
- ✅ 모든 기본 HTML 속성 지원

### 사용 위치

| 컴포넌트 | 주요 사용 페이지 |
|---------|----------------|
| LoginInput | `/login`, `/signup` |
| TextInput | 할 일 카드 모달, 대시보드 생성 |
| DateInput | 할 일 카드 모달 |
| TagInput | 할 일 카드 모달 |
| CommentInput | 할 일 카드 상세 페이지 |

