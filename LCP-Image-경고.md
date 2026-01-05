## 📌 문제 상황

랜딩 페이지를 구현 중, 브라우저 콘솔에서 아래와 같은 경고 메시지가 출력되었다.

Image with src "/images/landing/task-creation.png" was detected as the
Largest Contentful Paint (LCP).
Please add the "loading='eager'" property if this image is above the fold.

<img width="869" height="505" alt="스크린샷 2026-01-05 183236" src="https://github.com/user-attachments/assets/3b6f9533-807b-4243-9f54-a95492200896" />

화면 렌더링은 정상적으로 이루어지고 있었으며,
레이아웃 깨짐이나 기능적인 오류는 발생하지 않았다.

## ❓ 이슈의 원인

이 경고는 **에러(Error)가 아닌 성능 최적화를 위한 경고(Warning)** 이다.

Next.js는 페이지 로드 시점에 다음 과정을 수행한다.

1. 첫 화면(Above the Fold)에 표시되는 요소들을 분석
2. 그중 가장 큰 시각적 요소를 **LCP (Largest Contentful Paint)** 로 판단
3. 해당 요소가 이미지일 경우,
   - 개발자가 이 이미지를 "가장 중요한 이미지"로 의도했는지 확인

현재 상황에서는:

- HeroSection에 위치한 이미지가
- 페이지 진입 시 가장 큰 콘텐츠로 렌더링되었고
- 해당 이미지에 `priority` 또는 `loading="eager"` 옵션이 지정되지 않았기 때문에

Next.js가 다음과 같은 힌트를 제공한 것이다.

> "이 이미지가 LCP로 보이는데, 정말 중요한 이미지라면
> 미리 로드하도록 의도를 명시해 주세요."

라는 뜻임 하지만 SettingsSection의 이미지들은 다음 조건을 만족한다.

- 첫 화면 아래에 위치 (스크롤 필요)
- 카드 형태의 반복 UI
- `framer-motion`을 사용한 in-view 애니메이션

이러한 이미지들은 **LCP 대상이 아니며**,
`priority` 또는 `loading="eager"`를 지정할 필요가 없다.


⚠️ 주의 사항

모든 이미지에 priority를 사용하면 안 된다.

LCP 후보는 랜딩 페이지 기준 1개가 이상적이다.

SettingsSection, 카드 이미지, 스크롤 이후 이미지에는
priority를 사용하지 않는 것이 성능상 바람직하다.

