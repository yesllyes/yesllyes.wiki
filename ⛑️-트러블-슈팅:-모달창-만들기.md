## 1. 문제 상황

일반적인 모달 컴포넌트를 생성할 경우 z-index와 overflow: hidden속성을 주지 않는 경우 최상단에 위치하지 않는 문제가 발생하며, 자식 컴포넌트에서 렌더링이 되는 상황이라면, 부모의 Styled컴포넌트의 스타일에 영향을 받아 원하지 않는 형태의 모달창이 구성되었다.

## 2. 문제의 원인

다른 요소의 컴포넌트에서도 z-index가 적용되어 있어 어느부분에서 겹치게 되었는지 명확하게 파악이 되지 않았고, 각각 자식 컴포넌트에서 위치해 모달창과 Alert창을 구성하는 것과 isModal과 같은 state를 구성하는 것이 가독성 측면에서 좋아보이지 않았습니다.

## 3. 원인 해결을 위한 방법 고민
리액트 공식홈페이지에서 Portal이라는 것을 발견하였으며, Portal은 부모 컴포넌트의 DOM계층구조 바깥에 있는 DOM노드로 자식을 렌더링하는 최고의 방법이라고 나타내고 있습니다. 그래서 Portal을 활용해 App컴포넌트에서 벗어나 모달창을 구현하도록 하였습니다.

## 4. 해결 방법 도입 및 결과

Modal을 폴더구조를 나타내고 있는 모습이다.

```jsx
├── Alert
│   ├── CampaignAlert.jsx
│   ├── CommentAlert.jsx
│   ├── LogoutAlert.jsx
│   ├── PostAlert.jsx
│   └── styled.jsx
├── Modal.jsx
├── ModalButton.jsx
├── ModalPortal.jsx
├── ModalType
│   ├── CampaignModal.jsx
│   ├── ChatRoomModal.jsx
│   ├── CommentModal.jsx
│   ├── PostModal.jsx
│   └── UserModal.jsx
└── styled.jsx
```

<br>

```jsx
<ModalButton modalType="PostModal" postData={postData}>
	<img src={MoreVertical} alt="더보기 이미지" />
</ModalButton>
```

특정버튼을 클릭할 경우 모달창을 보여주기 위해 ModalButton컴포넌트를 생성하였다. 총 5개의 모달 Type이 존재하기 때문에 버튼을 생성할 때 modalType props를 넘겨 해당 Type에 맞는 modal을 보여주도록 설정하였다. 

```jsx
export default function ModalButton({
  children,
  modalType,
  postData,
  campaign,
  comment,
  updateCommentData,
}) {
  const [isOpenModal, setIsOpenModal] = useState(false);
  const handleOpenModal = () => {
    setIsOpenModal(true);
  };

  const handleCloseModal = () => {
    setIsOpenModal(false);
  };

  return (
    <>
      <button onClick={handleOpenModal}>{children}</button>
      {isOpenModal && (
        <Modal
          handleCloseModal={handleCloseModal}
          modalType={modalType}
          postData={postData}
          campaign={campaign}
          comment={comment}
          updateCommentData={updateCommentData}
        >
          {children}
        </Modal>
      )}
    </>
  );
}
```

Modal컴포넌트에서 chooseModal함수를 통해 해당 Type에 맞는 모달을 선택해서 렌더링을 진행하게 된다.

```jsx
const chooseModal = () => {
    switch (modalType) {
      case 'UserModal':
        return <UserModal />;
      case 'ChatRoomModal':
        return <ChatRoomModal />;
      case 'CommentModal':
        return (
          <CommentModal
            comment={comment}
            updateCommentData={updateCommentData}
          />
        );
      case 'PostModal':
        return <PostModal postData={postData} />;
      case 'CampaignModal':
        return <CampaignModal campaign={campaign} />;
      default:
        return <>잘못된 모달창입니다.</>;
    }
  };
```

## 5. 결론

확실하게 Portal을 사용하게 되니, z-index와 다른 속성들을 사용하지 않고서도 모달을 만들 수 있었다. 하지만 현재 Modal에서 버튼 클릭 시 Alert창을 또 보여주게 되고 그러는 과정에서 실제 기능들은 Alert컴포넌트에서 이루어지게 되기 때문에 불필요한 props들이 넘어가는 모습을 볼 수 있었고, 거치지 않아도 되는 props들이 많았기 때문에 모달안에서 모달을 생성을 자주 하는 경우에는 전역에서 모달을 관리하는 방법도 나쁘지 않다고 생각하게 되었다.