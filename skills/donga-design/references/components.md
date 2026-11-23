# UI 컴포넌트 가져오기 (SEED)

> **동아 디자인에서는:** 두클래스에 올리는 자료는 CSS와 JS가 모두 `index.html` 한 파일 안에 있어야 하고 외부 패키지를 불러오지 않는다. 그래서 SEED **패키지는 설치하지 않고**, 문서를 보고 구조와 동작만 따라 새로 짠다. 값은 늘 `assets/tokens.css`의 변수로 채우고, 선택자는 `.dc-content .클래스` 형태로 쓴다. 두클래스에 올리지 않는 독립 웹앱(React 등)이라면 아래 표를 그대로 따라도 되지만, 브랜드색은 동아 주색으로 덮어쓴다.

버튼, 바텀시트, 스위치, 입력 칸 같은 부품은 직접 처음부터 그리지 말고, 아래 순서로 공개 디자인 시스템에서 가져온다. 가져온 부품도 이 스킬의 규칙(강조색, 문구, 금지 목록, 점검표)을 따른다.

## 1. 어느 것을 쓸까

| 프로젝트 | 쓰는 것 | 이유 |
|---|---|---|
| React 웹앱, 그 밖의 React 프로젝트 | **SEED React 패키지** `@seed-design/react` + `@seed-design/css` | SEED는 Apache-2.0 공개 라이선스라 어디서나 쓸 수 있음 |
| React가 아닌 프로젝트(HTML 한 장, 바닐라 JS, Vue, Svelte), 두클래스 자료 | **SEED 문서 보고 새로 짜기**. 값은 `assets/tokens.css` | 패키지가 React 전용 |

- 프로젝트에 이미 쓰는 부품 라이브러리(shadcn/ui, MUI 등)가 있으면 그것을 유지하고, 겉모양만 이 스킬의 토큰으로 맞춘다. 사용자가 바꾸자고 할 때만 SEED로 옮긴다.
- SEED에 없는 부품(하단 고정 버튼, 큰 제목 머리 등)은 `references/patterns.md`의 설명대로 새로 짠다.

## 2. SEED 문서 보고 새로 짜기

SEED 문서에는 AI가 읽기 좋은 부품 설명이 있다. 부품의 **구조와 동작은 문서대로, 코드는 직접 새로** 짠다.

- 디자인 규칙: `https://seed-design.io/components/llms.txt` (부품마다 `https://seed-design.io/llms/components/<이름>.txt`에 구성, 속성, 가이드라인)
- 상호작용 상태: `https://seed-design.io/llms/react/components/concepts/interaction-states.txt`

**순서**
1. 만들 부품의 문서를 읽는다. 기억으로 짐작하지 않는다.
2. 문서에서 가져올 것: 구성(어떤 영역이 어디에 오는지), 크기 단계, 종류(채움과 연한 채움 등), 상태(누름, 비활성, 로딩), 동작, 쓰는 때와 쓰지 않는 때.
3. 값(색, 글자, 간격, 모서리)은 SEED 값이 아니라 `tokens.css`의 변수로 채운다.
4. 코드는 프로젝트의 방식(HTML, React, Vue)대로 새로 짠다.
5. SEED는 Apache-2.0이라 CSS 레시피(`@seed-design/css/recipes/*.css`)를 참고하거나 일부 가져와도 된다. 가져오면 파일 위에 출처와 라이선스(Apache-2.0)를 주석으로 남긴다.

**하지 않는 것**
- 다른 회사 전용 서체, 브랜드색, 이미지, 아이콘을 그대로 쓰지 않는다. 서체는 Pretendard나 시스템 글꼴, 색은 이 스킬의 주색을 쓴다.
- 클래스 이름, 화면 글, 파일 이름에 다른 회사 이름을 넣지 않는다. 그 회사 공식 화면처럼 보이게 하지 않기 위해서다.

## 3. SEED React (Apache-2.0)

**문서 (AI가 읽기 좋은 형식)**
- 전체 목록: https://seed-design.io/llms.txt
- React 부품 API: https://seed-design.io/react/llms.txt (부품마다 `https://seed-design.io/llms/react/components/<이름>.txt`)
- 디자인 규칙(Anatomy, Guidelines): https://seed-design.io/components/llms.txt

부품을 쓰기 전에 그 부품의 `.txt` 문서를 읽고, 속성과 사용 예를 확인한 뒤 쓴다. 기억으로 속성을 지어내지 않는다.

**설치 (Vite 기준)**
```sh
npm install @seed-design/react @seed-design/css
npx @seed-design/cli@latest init          # seed-design.json 만들기 (Node 22 이상)
npx @seed-design/cli@latest add ui:action-button   # 필요한 부품만 하나씩 추가
```
```ts
// main.tsx 맨 위
import "@seed-design/css/base.css";
```
```html
<!-- 다크 모드는 시스템 설정을 따른다 -->
<html data-seed-color-mode="system">
```

**자주 쓰는 부품과 이 스킬의 패턴 짝**
| 이 스킬 패턴 | SEED 부품 |
|---|---|
| 버튼 위계 | Action Button (`brandSolid`, `neutralWeak` 등 variant) |
| 하단 고정 버튼 | Action Button을 화면 아래에 고정 (Safe Area와 함께) |
| 대화상자 | Alert Dialog |
| 바텀시트 | Bottom Sheet |
| 토스트, 스낵바 | Snackbar |
| 켜고 끄기 | Switch |
| 선택 칩, 필터 | Chip, Chip Tabs |
| 탭 | Tabs |
| 목록 한 줄 | List |
| 빈 화면, 오류 | Result Section |
| 누르면 줄어드는 반응 | Scale Feedback |
| 로딩 | Skeleton |
| 상태 표시 | Badge, Callout |
| 입력 칸 | Text Field Input, Text Field Textarea |

**강조색을 SEED 기본 주황에서 이 스킬의 주색으로 바꾸기 (필수)**

SEED의 기본 브랜드색은 주황이다. 그대로 두면 다른 회사 브랜드처럼 보이므로, `base.css` 다음에 아래를 넣어 이 스킬의 테마색으로 바꾼다. `tokens.css`를 함께 불러온 상태여야 한다.

```css
:root, [data-seed-color-mode] {
  --seed-color-bg-brand-solid: var(--accent);
  --seed-color-bg-brand-solid-pressed: var(--accent-press);
  --seed-color-bg-brand-weak: var(--accent-weak);
  --seed-color-bg-brand-weak-pressed: var(--accent-weak-press);
  --seed-color-fg-brand: var(--accent-text);
  --seed-color-fg-brand-contrast: var(--accent-text);
  --seed-color-fg-on-brand-solid: var(--on-accent);
  --seed-color-stroke-brand-solid: var(--accent);
  --seed-color-stroke-brand-weak: var(--accent-weak-press);
}
```
바꾼 뒤 브랜드 버튼 하나를 그려서 색이 실제로 바뀌었는지 확인한다.

**아이콘:** 선 아이콘만 쓴다. 여러 색 아이콘은 쓰지 않는다.

**배포할 때:** Apache-2.0은 저작권 고지를 지키면 된다. npm으로 설치해서 쓰면 패키지 안의 LICENSE, NOTICE가 함께 들어간다. 부품 코드를 CLI로 복사해 고쳐 쓰는 경우에도 파일 맨 위 주석을 지우지 않는다.

## 4. 라이브러리 기본값과 이 스킬 규칙이 부딪힐 때

이 스킬 규칙이 이긴다.
- 브랜드색: 위처럼 테마색으로 바꾼다.
- 문구: 라이브러리 예시 문구("확인", "취소")를 그대로 쓰지 않는다. `references/writing.md`를 따른다.
- 강조 버튼 수: 라이브러리 예시에 채운 버튼이 여러 개 있어도 화면마다 하나만.
- 이모지, 가운데 점, 긴 대시 금지는 그대로.
