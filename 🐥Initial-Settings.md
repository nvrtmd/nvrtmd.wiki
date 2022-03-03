# Initial Settings 🐣
React.js + TypeScript + styled-components 환경에서의 초기 설정

## Basic Packages 📦
`$ yarn add react-router-dom @types/react-router-dom`

- routing을 위한 react-router-dom

`$ yarn add styled-components @types/styled-components`

- css styling을 위한 styled-components

`$ yarn add styled-components.macro`

- 개발자 도구 사용시 암호화되는 styled-components를 복호화된 상태로 보여주는 패키지

`$ yarn add styled-reset`

- 모든 css style을 reset하는 패키지

`$ yarn add -D prettier eslint-plugin-prettier eslint-config-prettier`

- TypeScript  prettier

`$ yarn add -D eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser`

- TypeScript eslint

`$ yarn add -D eslint-config-airbnb`

- airbnb의 eslint를 사용하는 패키지

## Directory Structure 📂

```
📦src
 ┣ 📂assets
 ┃ ┣ (📂images)
 ┃ ┣ (📂icons)
 ┣ 📂components
 ┃ ┣ 📂pages
 ┣ 📂constants
 ┣ 📂hooks
 ┣ 📂layout
 ┣ 📂scheme
 ┣ 📂styles
 ┃ ┣ 📜GlobalStyle.js
 ┃ ┣ 📜theme.js
 ┣ 📂utils
 ┣ 📜index.js
 ┗ 📜App.js
```


- App.js: routing을 위한 코드가 담긴 파일
- assets: 이미지, 아이콘 등 프로젝트에서 사용되는 자원들의  폴더
- components: 컴포넌트들의 폴더
- pages: 페이지 컴포넌트들의 폴더
- constants: 각종 상수 보관 폴더
- hooks: React의 custom hooks의 폴더
- layout: UI 공통 레이아웃 폴더
- scheme: 개발 중 사용되는 각종 type, interface의 폴더
- styles: 전역적으로 사용되는 style을 위한 폴더
  - GlobalStyle.js: style 초기화 또는 전역적으로 지정한 style을 위한 파일
  - theme.js: 전역적으로 사용할 색상, 반응형 디자인을 위한 기기의 최소 폭 등을 정의하는 파일
- utils: 다양한 파일에서 사용할 util function을 위한 폴더


## ESLINT Setting💎

```jsx
module.exports = {
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint', 'prettier'],
  extends: [
    'plugin:import/errors',
    'plugin:import/warnings',
    'plugin:prettier/recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ],
  rules: {
    'linebreak-style': 0,
    'import/prefer-default-export': 0,
    'prettier/prettier': 0,
    'import/extensions': 0,
    'no-use-before-define': 0,
    'import/no-unresolved': 0,
    'import/no-extraneous-dependencies': 0,
    'no-shadow': 0,
    'react/prop-types': 0,
    'react/jsx-filename-extension': 'off',
    'jsx-a11y/no-noninteractive-element-interactions': 0,
  },
};
```

- linebreak-style: 줄바꿈 관련 설정 (참고: [https://runebook.dev/ko/docs/eslint/rules/linebreak-style](https://runebook.dev/ko/docs/eslint/rules/linebreak-style)), 일관된 줄바꿈 시행을 위한 설정
- import/prefer-default-export: default export를 권장하는 설정
- prettier/prettier
- import/extensions: import path 관련 설정
- no-use-before-define: 선언되지 않은 식별자에 대한 참조 발생 시 경고
- import/no-unresolved: imported된 모듈의 resolve를 보장
- import/no-extraneous-dependencies: package.json에 선언되지 않은 외부 모듈을 import 해오는 것을 금지
- no-shadow: local scope에 속한 변수와 containing scope에 속한 변수가 같은 이름을 가질 때 발생하는 shadowing(혼란 발생, global 변수로의 접근이 불가능) 방지, shadowed된 변수 사용 금지
- react/prop-types: props의 누락 방지
- react/jsx-filename-extension: 파일 확장자를 정확히 확정하기 위한 설정
- jsx-a11y/no-noninteractive-element-interactions: interactive하지 않은 element에 이벤트 핸들러를 지원하지 않음

## Prettier Setting🔮

```jsx
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 120,
  "arrowParens": "always"
}
```