## lazy에 대한 공식 문서의 설명
`lazy` lets you defer loading component’s code until it is rendered for the first time.
`lazy`는 해당 컴포넌트가 처음으로 렌더링 될 때까지 그 컴포넌트의 코드를 로드하는 것을 지연시킬 수 있게 해줍니다.

### `lazy(load)`
Call `lazy` outside your components to declare a lazy-loaded React component:
```js
import { lazy } from 'react';  

const MarkdownPreview = lazy(() => import('./MarkdownPreview.js'));
```
React Component에 lazy-load를 적용하려면 `lazy`는 항상 컴포넌트 밖에서 불려져야 합니다.

### Parameters
- `load`: A function that returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) or another _thenable_ (a Promise-like object with a `then` method). React will not call `load` until the first time you attempt to render the returned component. After React first calls `load`, it will wait for it to resolve, and then render the resolved value’s `.default` as a React component. Both the returned Promise and the Promise’s resolved value will be cached, so React will not call `load` more than once. If the Promise rejects, React will `throw` the rejection reason for the nearest Error Boundary to handle.
- 파라미터 `load` :  Promise 혹은 또다른 thenable(= `then` 메서드를 가진 유사 Promise 객체)을 리턴하는 함수입니다. 리액트는 `load`에서 반환되는 컴포넌트를 처음으로 렌더링하려는 시도를 하기 전까지는 `load`를 호출하지 않습니다. 리액트가 `load`를 호출한 후에, `load`가 반환하는 Promise가 resolve될 때까지 기다릴 것이고, 그런 다음 resolve된 값의 `default` 프로퍼티를 리액트 컴포넌트로 렌더링할 것입니다. 최초 리턴된 Promise와 Promise의 resolved된 값 둘 다 캐싱될 것이기에, 리액트는 `load`를 더 이상 호출하지 않을 것입니다. 만약 Promise가 실패한다면(`reject`), 리액트는 이를 수습하기 위해 가장 가까운 에러 경계로  rejection 이유를 `throw`할 것입니다.

### returns

`lazy` returns a React component you can render in your tree. While the code for the lazy component is still loading, attempting to render it will _suspend._ Use [`<Suspense>`](https://react.dev/reference/react/Suspense) to display a loading indicator while it’s loading.
`lazy`는 tree에 렌더할 수 있는 리액트 컴포넌트를 반환합니다. lazy 컴포넌트를 위한 코드가 여전히 로드중에 있다면, 렌더하려는 시도는 중단될 것입니다. lazy 컴포넌트의 코드가 아직 로드중이라면`<Suspense>`를 활용해서 화면에 아직 로딩중임을 표시하세요.