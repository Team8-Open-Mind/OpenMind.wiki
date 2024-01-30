## 개요
```html
...
<body>
    <div id="root"></div>
    <div id="portal"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
...
```
스타일은 분리하고 싶되, 컴포넌트끼리는 연결시키고 싶을 때 유용하게 사용할 수 있는 것이 portal이다.
위처럼 portal이라는 div를 하나 더 생성하여 포탈의 기점으로 잡아 사용한다.

<br />
<br />
<br />

## portal 연결하기

```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```
원래 리액트는 위처럼 index.html 파일의 root div를 기점으로 그곳에 컴포넌트를 집어넣으면서 갈아끼우는 형태이다.

```jsx
import ReactDOM from 'react-dom';

const Portal = ({ children }) => {
  return ReactDOM.createPortal(children, document.getElementById('portal'));
};

const PortalContainer = ({ children }) => {
  return <Portal>{children}</Portal>;
};

export default PortalContainer;
```
포탈은 그 root div에 생성하는 것이 아니라 내가 생성하고 싶은 div(혹은 다른 태그)를 골라서 거기다가 작업을 한다고 생각하면 된다.
위와 같이 react-dom에서 제공해주는 createPortal로 연결할 수 있다.

<br />
<br />
<br />

## portal 사용처 예시
이런 식으로 사용할 수 있다.
```jsx
const MainPage = () => {
...

  return (
    <>
      <DocumentTitle>이름 등록 페이지</DocumentTitle>
      <StBackground>
        ...
      </StBackground>
      <PortalContainer>
        {isModalOpen && <Toast closeModal={toggleModal}>내 계정이 삭제 되었습니다.</Toast>}
      </PortalContainer>
    </>
  );
};
```

<br />
<br />
<br />

## 어떻게 스타일은 분리되는데 프롭은 전달받을 수 있는가?
react가 문서를 직접 렌더링하는 것이 아니라 react는 메모리 상에서 돌아가면서 virtual DOM으로 가상의 돔을 형성한 후에 브라우저에 최종적인 렌더링을 하도록 전달하는 중간 매개체라고 생각하면 좋다. 그렇기 때문에 리액트의 가상돔이 메모리 상에서 돌아갈 때는 자바스크립트 형태로 존재하므로 prop은 이 때 전달된다. 그래서 실제 렌더링 되었을 때 스타일은 분리시킬 수 있고 prop도 전달받을 수 있는 것이다.


