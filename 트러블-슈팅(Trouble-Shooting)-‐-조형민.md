# 트러블슈팅

## 1\. `Uncaught SyntaxError: Unexpected token '<'`에러
### 문제 해결을 위한 기본 단계

1. **문제 파악**
    - `Uncaught SyntaxError: Unexpected token '<'`에러
    - 브라우저가 jsx문법을 이해하지 못하는 문제

2. **환경 확인 및 시도**
    - useModal.js 라는 파일에서 에러가 발생했었다.
```js
import { useState } from 'react';

import { useCloseModal } from './useCloseModal';

const useModal = () => {
  const [Modal, setModal] = useState(null);

  const [ModalInfo, setModalInfo] = useState({
    closeModalCallback: null,
  });

  const { isModalOpen, modalRef, toggleModal } = useCloseModal();

  const closeModal = (closeModalCallback) => {
    toggleModal();

   ...

  /**
   * toggleAndSetModal에서 담은 ModalComponent
   */
  const ModalComponent = (directProps) => {
    const validProps = {};

    Object.keys(ModalInfo).forEach((key) => {
      if (ModalInfo[key]) validProps[key] = ModalInfo[key];
    });

    // directProps override ModalInfo
    if (directProps && typeof directProps === 'object') {
      Object.keys(directProps).forEach((k) => {
        validProps[k] = directProps[k];
      });
    }

    if (!Modal) throw new Error('ModalComponent property should be passed to toggleAndSetModal function');
    
    // 🚨 문제의 부분
    return <Modal modalRef={modalRef} closeModal={() => closeModal(ModalInfo.closeModalCallback)} {...validProps} />;
  };

  return { isModalOpen, toggleAndSetModal, ModalInfo, ModalComponent };
};

export { useModal };

```
처음에는 문법의 문제인 줄 알고 코드를 다시 살펴봤다.

### 일반적인 문제와 해결 방법
- **해결:**
브라우저가 해당 jsx 문법을 이해하지 못한 것인데, 이 때 파일 확장자명을 `js`에서 `jsx`로 변경시켜서 리액트 컴포넌트 문법이라는 것을 인식시켜서 해결할 수 있었다.
