## 계기
Map에 핀 모양이 아닌 가격표 모양으로 표시가 되고, 클릭시 숙소이름과 위치가 간단히 `Callout`으로 나오길 바람.

### 문제
AnnotaionView의 Callout 속성을 true로 주어도 `Callout이 불리지 않는 상황` 발생

### 원인
핀모양이 아니라 가격표모양으로 만들기 위해서 `UILabel을 AnnotaionView에 addSubView`헀다.  
UILabel은 자체로 `intrinsicContentSize` 가 있기 때문에, AnnotaionView의 크기를 따로 설정안해줘도 된다고 생각했기 때문이다.  
하지만, UILabel로 가득한 AnnotationView는 `Touch를 인식하지 못하였고` Callout이 불려지지 않은 것

### 해결
MKAnnotationView의 크기를 UILabel에 의존하지 않고 `View자체에 Frame값을 준다`(Label이랑 똑같이)

~~~swift
self.backgroundColor = .white

self.frame = priceLabel.frame   //Touch를 인식하기 위해 설정
self.addSubview(priceLabel)

self.canShowCallout = true
~~~

### 실행모습

<img width="296" alt="스크린샷 2022-05-25 오후 11 43 50" src="https://user-images.githubusercontent.com/80263729/170289932-cd0fc5fc-ec4d-45ce-a0e7-b47b5dfcf771.png">

