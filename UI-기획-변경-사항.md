# UI/UX 개선

## 리스트페이지(/list)

### 다음페이지버튼

<img width="315" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/7bbc58d8-1f46-4837-9eaf-5a720b771781">

<img width="310" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/8033b632-a5e9-4404-992a-d405f27352a2">


### 개선 이유/불편함

- 리스트페이지에 들어가서 페이지의 사이즈를 변경하면 페이지에서 보여지는 카드의 개수가 달라진다. 처음에는 리스트의 카드를 재배열하여 카드를 보여주려고 했으나, 아래 기술할 문제의 이유/구현 난이도의 문제로 개선을 하게 되었다.

### 변경전과 변경후의 UX(user experience)의 차이

- 변경전
    - 유저가 찾는 카드가 다른 페이지로 사라지는 문제
    - 페이지를 기억해서 카드를 찾을 수 없다
- 변경후
    - 다음에 페이지가 이어지고 있다는 것을 알려줄 수 있음
    - 카드의 개수는 변하지 않기때문에 화면사이즈 변경이 자유롭다

### 디자인의 이유/고려한 점

- 카드가 비어있다면 마지막 페이지라고 착각할 수 있기때문에 다음페이지라는 문구를 사용해 명시적으로 이 페이지가 마지막 페이지가 아니라는 것을 알려주어야 했다.
- 닉네임에 사용한 폰트와 같은 폰트를 사용해 통일감을 주었다.
- 배경색과는 다르되, 카드보다 눈에 띄어서는 안된다. 따라서 border를 지우고 배경색으로 배경과 구별할 수 있도록 디자인.
- 화살표를 넣어서 다른 페이지로 이동하는 것이 아닌, 다음 페이지로 이동한다는 것을 알기쉽게 디자인.

### 카드가 없을 경우 보여주는 화면

<img width="661" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/a575abe0-dbc7-4647-8429-675b44a67918">


### 추가 이유/불편함

보여줄 카드가 없을 경우, 카드가 없는건지 로딩이 끝나지 않은건지 알 수 없다. 

### 변경전과 변경후의 UX(user experience)의 차이

- 명시적으로 질문을 할 수 있는 사람이 없다는것을 알려줄 수 있다.

### 디자인의 이유/고려한 점

‘아직 질문을 받고있는 사람이 없습니다’도 고려되었으나, 오픈마인드라는 서비스의 제목을 참고하여 ‘아직 마음을 열고있는 사람이 없습니다’로 변경. 따라서 버튼도 ‘내 마음 열러가기’ = ‘질문을 받기위한 계정 생성하러 가기’ 로 결정하였다. 

---

## post/answer페이지

### 결과물

<img width="313" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/f101c583-3363-4880-863e-d2c1f7a1a729">

상단

<img width="306" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/b50b202c-1cf9-46f5-b7fc-049060dbec14">

하단

### 상단 프로필영역

<img width="313" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/361cb43b-0468-4964-a5cc-2dd36624b13b">

변경 전

<img width="317" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/b397287b-30ec-46d3-90ba-0a4e887e8272">

변경 후

### 변경점

- 내비게이션바 추가
- 배경이미지를 최하단으로 이동 및, 스크롤해도 움직이지 않도록 화면상에 고정

### 변경 및 추가 이유/불편함

- 상단에 정보가 많아서 어지러워보인다.
- 현재 있는 페이지가 질문을 하는 페이지인지, 받은 질문에 답하는 페이지인지 헷갈릴 수 있다. 
- 질문하러/답변하러 바로 갈 수 있는 버튼이 없다. 

### 변경전과 변경후의 UX(user experience)의 차이

- 리스트페이지를 거치지 않고 바로 원하는 페이지로 이동할 수 있다. 
- 필요한 정보가 한 눈에 들어올 수 있다. 

### 디자인의 이유/고려한 점

- 정보가 정리되어 보이는가
- 배경이미지가 document최하단에 있는게 좋을지, 화면기준으로 붙어있는게 좋을지 고민해서 무한스크롤인것을 고려해서 화면기준으로 설정

## 답변 전 피드카드

<img width="313" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/a7d147b0-64d3-4212-94bc-c0905b241f1e">

변경 전

<img width="313" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/a70e8ba1-be3f-46a0-862c-ee28adcab22b">

변경 후

### 변경점

- 케밥버튼 삭제
- 답변 거절하기를 버튼 아래로 이동
- 삭제하기 버튼의 위치 및 문구 수정
- 좋아요버튼 문구 수정 및 싫어요버튼 삭제
- 답변 거절 배지 없음 (답변 완료 + 거절되었습니다 텍스트로 보여줌)



### 변경 및 추가 이유/불편함
- 

### 변경전과 변경후의 UX(user experience)의 차이

- 답변 거절 배지 생김 (답변 거절 + 거절되었습니다 텍스트로 보여줌)

### 디자인의 이유/고려한 점

## 삭제버튼 alert

<img width="479" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/f3bf6c90-f4ba-4f80-9b8b-37e89fa7f6b0">

### 추가 이유/불편함

전체 피드를 삭제한다는 것은 질문과 답변 모두 삭제하는 회원탈퇴와 같은 개념이기때문에 삭제를 하면 돌이킬 수 없다. 따라서 삭제하기 전에 한 번 더 쿠션을 넣어주었다. 

### 변경전과 변경후의 UX(user experience)의 차이

- 

### 디자인의 이유/고려한 점

## 답변완료 피드카드

<img width="671" alt="image" src="https://github.com/Team8-Open-Mind/OpenMind/assets/134386378/e7ef82c8-ecaf-4703-86fc-73953d52bd21">

### 변경점

- 수정하기 버튼을 케밥버튼이 아닌 바깥쪽에 배치
- 최상단으로 이동할 수 있는 버튼을 추가

### 변경 및 추가 이유/불편함

### 변경전과 변경후의 UX(user experience)의 차이

- 

### 디자인의 이유/고려한 점

답변완료 카드에서만 수정하기 버튼이 나타남.