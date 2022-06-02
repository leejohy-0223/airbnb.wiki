## 계기
Cell에는 HouseInfo모델의 값들이 들어가고, `Heart Button은 isWish`라는 값에 따라서 View가 달라진다.  
하트 버튼 클릭시 특정 index의 HouseInfo isWish의 값이 변경이 되고 이 값을 observe하는 ViewController는 TableView를 reload 시킬 것이다.
>이때 모든 TableView가 아닌 특정 Row만 바꿀 수 있을까?

## 문제점
1. Bind된 값이 isWish값이 아니라 HouseInfo의 배열이기 때문에 bind된 값으로 하나의 HouseInfo가 오는 것이 아니라 `배열 전체`가 온다.  
>Cell을 그리기 위해 Datasoure에 값을 전달 해주어야하는데, 바뀐 Cell의 정보만 주는게 아니라 배열 전체를 바꾸어줘야함(비효율적)

2. 1번과 같은 상황이 발생한다면 tableView 전체를 reload해주어야 하기때문에 성능상 비효율.

## 해결방안
1. `HouseInfo 배열에서 isWish값만 빼서 따로 binding`시킨다.  
-> (houseInfo배열안에서 isWish 추출 및 배열 생성) -> (Touch) -> (isWish배열값 변경) -> (isWish배열값에 따라 houseInfo배열값 변경) -> (sWish배열을 observe하던 ViewController dataSource변경) -> (tableView reload)  
>로직이 너무 복잡하고, TableView전체를 Reload함.

2. `isWish 값을 Observe하지말고 CardIndex를 Observe` 시도.  
-> (Touch) -> (ViewModel의 CardIndex값 변경) ->(CardIndex를 observe하던 ViewController dataSource변경) -> (특정 TableView Row reload)

## Flow
![스크린샷 2022-06-02 오전 11 07 48](https://user-images.githubusercontent.com/80263729/171532850-a8c6ae4d-eb28-4803-87ec-72715b9870fa.png)

