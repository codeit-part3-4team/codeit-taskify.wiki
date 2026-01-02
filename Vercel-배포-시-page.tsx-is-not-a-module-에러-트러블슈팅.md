
<img alt="image" src="https://github.com/user-attachments/assets/838bff8c-5f2f-4c42-bbd0-56fb86529a4b" />



## 문제 상황
Vercel에서 Next.js 프로젝트를 배포하는 과정에서 빌드는 정상적으로 완료되었지만, TypeScript 단계에서 아래와 같은 에러가 발생했다.

```tsx
Type error: File '.../page.tsx' is not a module.
```
에러가 발생한 파일은 App Router 구조 하위의 `page.tsx`였다.


<br><br>

## 원인

Next.js App Router에서 page.tsx 파일은 반드시 모듈(module) 이어야 한다.
즉, 해당 파일에는 최소 하나 이상의 export가 존재해야 한다.

하지만 문제의 page.tsx 파일은 다음과 같은 상태 중 하나였다. 

- **1. export default가 없는 컴포넌트** 
- **2. 타입 정의만 있고 실제 컴포넌트가 없음**
- **3. 주석만 존재하거나 빈 파일 상태**

이 경우 TypeScript는 해당 파일을 모듈이 아닌 스크립트 파일로 인식하고, 빌드 단계에서 에러를 발생시킨다.

<br><br>

## 해결방법
- page.tsx에 반드시 export default로 컴포넌트를 내보내도록 수정한다.

```tsx
export default function Page() {
  return null;
}
```
실제 구현이 아직 없더라도, 위와 같이 최소한의 export를 추가하면 빌드는 정상적으로 통과된다.

<br><br>

## 왜 로컬에는 문제 없었는데??

`next dev` 환경에서는 비교적 느슨하게 동작하지만, `Vercel`의 next `build` 단계에서는 App Router 규칙을 엄격하게 검사하기 때문에 배포 시점에 에러가 발생했다.

<br><br>

## 여기에 더해..

앞서 말한대로 버셀 빌드단계에서는 좀 더 규칙을 엄격하게 검사한다. 따라서 코드의 오타나, 타입에러 같은것들도 깔끔하게 고쳐야 제대로 배포가 이루어진다. <div style="background: yellow">테스트한다고 날려쓴 것들이 이번 버셀 에러의 가장 큰 문제였다.</div>

