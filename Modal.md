# Taskify 모달 컴포넌트 가이드

<img width="695" height="413" alt="image" src="https://github.com/user-attachments/assets/19d1b0e7-3343-4230-ab6a-f8aa49cbb23b" />

## 1. Modal + DefulatModal(항상 같이 사용)

**용도**: Modal - 모달창 레이아웃(오버레이)<br>
**용도**: DefulatModal - 모달창 안에 들어가는 콘텐츠

## Props(Modal.tsx)

#### `type?: 'default' | 'alim'`
* `default`: 일반 모달 (기본 콘텐츠용)
* `alim`: 알림 / 확인 전용 모달 (AlimModal 계열)


#### `size?: 'default' | 'large' | 'custom'`
- `default`: 기본 모달 사이즈
- `large`: 확장된 모달 사이즈
- `custom`: `width` 값을 직접 지정해 사용하는 커스텀 사이즈


#### `width?: number | string`
- `size="custom"`일 때 사용
- 모달의 너비를 직접 지정



#### `children: React.ReactNode`
- 모달 내부에 렌더링될 실제 콘텐츠


#### 기타
- `React.ComponentPropsWithoutRef<'div'>`를 상속
- `className`, `onClick` 등 `div` 속성 사용 가능

<br><br>

## **사용 예시**
```tsx
// 기본 모달
<Modal>
  <DefaultModal title="기본 모달">
    <div>{children}</div>
  </DefaultModal>
</Modal>

// Large(width) 사이즈 모달
<Modal size="large">
  <DefaultModal title="Large 모달">
    <div>{children}</div>
  </DefaultModal>
</Modal>

// 알림(alim) 타입 모달
<Modal type="alim">
  <DefaultModal message="알림 메시지" />
</Modal>
 
// 커스텀 너비 모달
<Modal size="custom" width={600}>
  <DefaultModal title="Custom Width 모달">
    <div>{children}</div>
  </DefaultModal>
</Modal>
 
 // 커스텀 너비 (string 허용)
<Modal size="custom" width="720px">
  <DefaultModal title="Custom Width 모달">
    <div>{children}</div>
  </DefaultModal>
</Modal>
```

<br><br><br><br>


## 2. DefulatModal

## Props
- title: 모달 제목 텍스트
- message: 모달 설명 / 안내 메시지
- actionsButton: 하단에 렌더링될 액션 버튼 영역
- children: 커스텀 콘텐츠 영역
- closeButton: 닫기 버튼 표시 여부
- 기타: React.HTMLAttributes<HTMLDivElement> 상속 → className, onClick 등 div 속성 사용 가능


## 사용예시
```tsx
<DefaultModal
  title="제목 입력"
  message="메세지 입력"
  actionsButton={
    <>
      <ModalButton variant="secondary" onClick={onClose}>
        취소
      </ModalButton>
      <ModalButton type="submit" form="card-form">
        생성
      </ModalButton>
    </>
  }
>
  {children 영역}
  <form id="card-form">
    <TextInput label="제목" />
  </form>
</DefaultModal>
```



<br><br><br><br>


## 3. Alim

<img width="613" height="453" alt="image" src="https://github.com/user-attachments/assets/5a3ee122-e944-4e36-8901-2f1623811503" />


**용도**: 간단한 알림 메시지를 표시하기 위한 모달 콘텐츠 컴포넌트 입니다.

## Props
- message: 알림에 표시될 메시지 텍스트
- buttonText: 확인 버튼에 표시될 텍스트

## 사용예시
```tsx
// 기본 사용
<Modal type="alim">
  <AlimModal message="비밀번호가 일치하지 않습니다." />
</Modal>

// 버튼 텍스트 커스터마이즈
<Modal type="alim">
  <AlimModal message="삭제되었습니다" buttonText="닫기" />
</Modal>
```

<br><br><br><br>

## 반응형 대응
- 모바일(743px 이하)에서 수정 됨.

<br><br><br><br>

## [필독]모달 사용 방법(Router방식)
- 모달은 상태(`isOpen`)로 제어하지 않고, **라우팅 이동**으로 실행된다.

- 공식문서: [[링크]](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes)
- 트러블슈팅글: [[링크]](https://github.com/codeit-part3-4team/codeit-taskify/wiki/isOpen-%EC%97%86%EC%9D%B4-%EB%AA%A8%EB%8B%AC%EC%9D%84-%EA%B5%AC%ED%98%84-App-Router%EC%99%80-Parallel-Routes-%EC%A0%81%EC%9A%A9%EA%B8%B0)

### 예시 1

<img width="977" height="678" alt="image" src="https://github.com/user-attachments/assets/7b6906eb-1b94-4bc8-8cab-3b2adc612ae3" />

<br>

```tsx
// 링크로 모달을 실행시킵니다.
<Link href={'/dashboard/create'}>대시보드 생성 모달 열기</Link>
```
현재 페이지가 /dashboard일 때 위 링크를 클릭하면 URL이 /dashboard/create로 변경됩니다.

모달 UI는 다음 경로에서 렌더링됩니다.

```tsx
app/@modal/(.)dashboard/create/page.tsx
```
`(.)dashboard`는 현재 `/dashboard` 페이지를 유지한 채, `@modal` 슬롯에 `create` 모달을 렌더링하도록 가로채는 역할을 합니다.

그 결과, 배경은 대시보드 페이지 그대로 유지되고 create모달이 위에 띄워지며 이때 url은 dashboard/create로 바뀝니다.

### dev브랜치에서 Test

1. 브랜치를 `dev`로 이동
2. npm run dev 실행
3. localhost:/root/mydashboard로 이동
4. '대시보드 생성 모달 열기' 클릭
5. localhost:/dashboard/create로 url이 바뀌면서 모달창 열림.


<br><br><br><br>

### 예시 2

<img width="961" height="705" alt="image" src="https://github.com/user-attachments/assets/bf1e9b14-2c3e-41eb-afa8-e01eaeab7d85" />


<br>

```tsx
<Link href={`/card/${card.id}`}>카드 상세 모달 열기</Link>
```
현재 페이지가 /dashboard/[dashboardId]일 때 위 링크를 클릭하면 URL이 /cards/[cardId]로 변경됩니다.
**url경로는 `@modal`에서 수정가능합니다.**

현재 테스트 모달 UI는 다음 경로에서 렌더링됩니다.

```tsx
app/@modal/(.)card/[cardId]/page.tsx
```

`(.)card`는 현재 `/card` 페이지를 유지한 채, `@modal` 슬롯에 `[cardId]` 모달을 렌더링하도록 가로채는 역할을 합니다.

그 결과, 배경은 대시보드 상세 페이지 그대로 유지(대시보드 상세페이지에서 모달을 열었기 때문에)되고 카드 상세 모달이 위에 띄워지며 이때 url은 현재 @modal 안 폴더구조인 card/[cardId]로 바뀝니다.

### dev브랜치에서 Test

1. 브랜치를 `dev`로 이동
2. npm run dev 실행
3. localhost:/root/dashboard/17226로 이동
4. '카드 테스트', '카드 테스트-2' 클릭
5. localhost:/card/[cardId]로 url이 바뀌면서 모달창 열림.










