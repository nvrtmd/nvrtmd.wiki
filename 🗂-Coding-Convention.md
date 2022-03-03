# 기본 규칙📌

- 줄임말 사용하지 않는다.
- 협업 시 타 개발자가 이름을 통해 정보를 바로 파악할 수 있도록 한다 → 코드리뷰 시 참고
- 반복 시 map() 함수를 사용한다.
- 절대경로를 사용한다.

## 네이밍 관련 규칙✏️

- `PascalCase` : type, interface, React component(function, class)
- `camelCase` : variable(const, let), JavaScript function, custom hook, props
- `UPPER_SNAKE_CASE` : [tuple](https://ahnheejong.gitbook.io/ts-for-jsdev/03-basic-grammar/array-and-tuple)(`as const` 등)
- 어떤 값으로부터 다른 값을 계산하는 함수 : `get___From( ... )`
    
    e.g. `getTodayFrom(date: Date, index: number)`
    

# 변수명

- 최대 3, 4 단어로 구성한다.

## 전역 상태 관리 시 상태명

- Reducer 작성 시 (상태의 이름과 관련된) 명사 + ‘Reducer’

# 함수명

- 3,4 단어 구성을 기본으로 하되, 설명적으로 작성하기 위해 발생한 예외는 허용한다.
- 일반 함수: 동사 + 명사의 조합
    - ex: getUserProfileImage()
- 이벤트 핸들러: handle + 명사 + 동사의 조합
    - ex: handleNameChange()
    

# 컴포넌트명

## Next

### 페이지 컴포넌트

```
// pages/index.tsx

function HomePage() {
  return <div>Welcome to Next.js!</div>}

export default HomePage
```

- 위와 같이 `pages` 폴더에 포함된 [페이지 컴포넌트 이름](https://nextjs.org/docs/getting-started#manual-setup)은 `___Page`로 지정한다.
- 페이지 컴포넌트 경로는 원활한 수정과 불필요한 diff 생성을 방지하기 위해 `[id].tsx` 대신 항상 `[id]/index.tsx` 파일을 통해 동적 라우팅을 정의한다.

# 중괄호

```
if ( ) {
  ...
} else if ( ) {
  ...
} else {
  ...
}

function functionName() {
  ...
}
```

- 원활한 수정과 불필요한 diff 생성을 방지하기 위해 `for, if, function` 등에서 중괄호는 생략하지 않는다.

# Import

- `import ... from ...` 문의 순서는 신경쓰지 않는다. (vscode '빠른 수정' 기본값은 패키지 이름 기준 ABC순)
- React 17에선 번들 사이즈 최적화를 위해 [컴포넌트를 정의할 때](https://ko.reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html) `import React from 'react'`문을 넣지 않는 것을 권장한다.

# Export
`export default function ComponentName() {
  return <div>Component입니다.</div>;
}
`

- 함수 또는 컴포넌트 이름 앞에 export default 키워드 삽입
- 파일 상단에서 export

# 함수 정의

- 익명 함수(anonymous function)는 [화살표 함수](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/%EC%95%A0%EB%A1%9C%EC%9A%B0_%ED%8E%91%EC%85%98)로(arrow function), 이름 있는 함수(named function)는 `function` [키워드](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions)로 정의한다.

# 메모이제이션

컴포넌트 props로 넘겨주는 값은 `useMemo()`를 통해, 함수는 `useCallback()`를 통해 [메모이제이션](https://ko.wikipedia.org/wiki/%EB%A9%94%EB%AA%A8%EC%9D%B4%EC%A0%9C%EC%9D%B4%EC%85%98)하는 것을 권장한다. 만약 props를 받는 컴포넌트가 [memo()로 감싸진 컴포넌트](https://ko.reactjs.org/docs/react-api.html#reactmemo)(순수 컴포넌트)면 [무조건](https://ui.toast.com/weekly-pick/ko_20190731) 메모이제이션을 해야 한다.

# 이벤트 핸들러 네이밍

```
import { MouseEvent as ReactMouseEvent, useCallback, useState } from 'react'

function FunctionComponent() {
  const [searchTerm, setSearchTerm] = useState('')

  // 이벤트 핸들러 함수
  const handleClickSearchButton = useCallback(
    (e: ReactMouseEvent<HTMLElement, MouseEvent>) => {
      ...
    },
    [...]
  })

  const handleChangeSearchTerm = useCallback(
    (e: ChangeEvent<HTMLInputElement>) => {
      setSearchTerm(e.target.value)
    },
    [],
  )

  // 이벤트 핸들러 prop
  return (
    <>
      <SearchInput searchTerm={searchTerm} onChange={handleChangeSearchTerm} />
      <SearchButton onClick={handleClickSearchButton} />
    </>
  )
}

export default FunctionComponent
```

- 이벤트 핸들러를 받는 prop 이름은 `on___`으로 짓고, 이벤트 함수 이름은 `handle___`로 짓는다.

# Custom Hook 정의

```
// use___.ts

type Options = {
  ...
}

function use___({ ... }: Options) {
  ...
}

export default use___
```

- [Custom Hook의 이름](https://ko.reactjs.org/docs/hooks-custom.html)은 `use___`로 지정한다. Custom Hook 안에선 [JSX 사용을 지양](https://stackoverflow.com/questions/62186513/confusion-about-this-react-custom-hook-usage)하고, 다른 React Hook이나 JavaScript 로직 위주로 작성한다.

# 상태 관리

- 웬만하면 전역 상태 대신 지역 상태로 처리하는 것을 권장한다. 이유는 다른 언어에서 전역 변수 대신 지역 변수 사용을 권장하는 것과 비슷하다. 전역 상태를 사용하려면 Redux를 사용한다.
- 한 상태를 여러 컴포넌트가 공유해야 할 땐 상태 관리 로직을 공통된 [상위 컴포넌트로 올리는 것](https://ko.reactjs.org/docs/lifting-state-up.html)을 권장한다.

# Styled Components

- 모든 `styled` 변수는 해당 컴포넌트 파일에 정의하는 것을 권장한다.
- 다른 컴포넌트랑 같은 css를 공유할 땐 `export`를 활용한다.
- style 정의부는 파일 하단에 모아둔다.

# Wrapper

```
import styled from 'styled-components'
import { ThirdPartyStyledComponent } from 'third-party-css-library'

const StyledComponent = styled(ThirdPartyStyledComponent)`
  margin: 1rem;
  ...
`
```

- DOM 트리가 깊어질수록 렌더링 속도가 [느려지기 때문에](https://web.dev/dom-size/), 외부 CSS 라이브러리에 있는 컴포넌트는 Wrapper 컴포넌트를 사용하지 않고 가능하면 해당 컴포넌트를 상속해 스타일을 적용하는 것을 권장한다.

## CSS

> In programming languages the word container is generally used for structures that can contain more than one element.
> 
> 
> A **wrapper** instead is something that wraps around a single object to provide more functionalities and interfaces to it.
> 

```jsx
<ul class="items-container">
    <li class="item-wrapper">
        <div class="item">...</div>
    </li>
    <li class="item-wrapper">
        <div class="item">...</div>
    </li>
    <li class="item-wrapper">
        <div class="item">...</div>
    </li>
    <li class="item-wrapper">
        <div class="item">...</div>
    </li>
    <li class="item-wrapper">
        <div class="item">...</div>
    </li>
</ul>
```

- container - wrapper - box - item(Button, ProfileImage ...) 순으로 nested 된다.

# 그 외 규칙들 (airbnb)

## Omit the value of the prop when it is explicitly true.

- eslint: `[react/jsx-boolean-value](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-boolean-value.md)`

```
// bad
<Foo
  hidden={true}
/>

// good
<Foo
  hidden
/>

// good
<Foo hidden />
```

## We don’t recommend using indexes for keys if the order of items may change.

```
// bad
{todos.map((todo, index) =>
  <Todo
    {...todo}
    key={index}
  />
)}

// good
{todos.map(todo => (
  <Todo
    {...todo}
    key={todo.id}
  />
))}
```

## If your component has multiline properties, close its tag on a new line.

- eslint: `[react/jsx-closing-bracket-location](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)`
    
    ```
    // bad
    <Foo
      bar="bar"
      baz="baz" />
    
    // good
    <Foo
      bar="bar"
      baz="baz"
    />
    ```
    

## Use arrow functions to close over local variables.

- It is handy when you need to pass additional data to an event handler.
- Although, make sure they [do not massively hurt performance](https://www.bignerdranch.com/blog/choosing-the-best-approach-for-react-event-handlers/), in particular when passed to custom components that might be PureComponents, because they will trigger a possibly needless rerender every time.
    
    ```jsx
    function ItemList(props) {
      return (
        <ul>
          {props.items.map((item, index) => (
            <Item
              key={item.key}
              onClick={(event) => { doSomethingWith(event, item.name, index); }}
            />
          ))}
        </ul>
      );
    ```
    


### 참고
- [https://velog.io/@gwak2837/React-코딩-규칙](https://velog.io/@gwak2837/React-%EC%BD%94%EB%94%A9-%EA%B7%9C%EC%B9%99)
- [https://airbnb.io/javascript/react/](https://airbnb.io/javascript/react/)