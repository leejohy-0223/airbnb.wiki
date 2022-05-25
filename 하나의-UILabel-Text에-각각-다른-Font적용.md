## 계기
디자인 요구사항에 나와있는 바에 따르면 거의 같은 라인에 별점모양 이미지와 Text들이 있었다.  

<img width="262" alt="스크린샷 2022-05-25 오후 11 50 51" src="https://user-images.githubusercontent.com/80263729/170291925-94f2123c-a447-44c0-9226-d9586492b5a6.png">

### 고민
이미지는 ImageView로 Text들은 UILabel로 묶어서 `StackView로 사용`할 수 있겠지만, `더 추가될 내용이 없는데 굳이 StackView를 써야할까?`  
`하나의 UILabel`로 처리를 하지 못할까?

### 문제
UIButton과 달리 UILabel은 `image를 추가할 수 있는 속성`이 없없다.

### 해결
해결 `NSAttributedString` & `NSTextAttachment`를 이용 해결 

- 먼저 중복되는 코드를 줄이고 보다 효과적으로 NSAttributedString을 만들기 위해 extension을 선언

~~~swift
extension NSMutableAttributedString {
    func setting(string: String, fontSize: CGFloat, weight: UIFont.Weight, color: UIColor) -> NSMutableAttributedString {
        let font = UIFont.systemFont(ofSize: fontSize, weight: weight)
        let attributes: [NSAttributedString.Key: Any] = [.font: font, .foregroundColor: color]
        self.append(NSAttributedString(string: string, attributes: attributes))
        return self
    }
}
~~~

- 별표처리
~~~swift
guard let starImage = UIImage(systemName: "star.fill") else { return }
let redStar = starImage.withTintColor(.red, renderingMode: .alwaysTemplate)
let imageAttachment = NSTextAttachment(image: redStar)
~~~

- 각 요소들을 NSMutableAttributedString으로 만들어 주고 합친다.
~~~swift
let labelText = NSMutableAttributedString()

// 별점
let ratingText = NSMutableAttributedString()
    .setting(string: "\(rating)  ",
             fontSize: Constants.Label.mapCardRatingFontSize,
             weight: .regular,
             color: .label)
...
        labelText.append(NSAttributedString(attachment:imageAttachment))
        labelText.append(ratingText)
        labelText.append(reviewCountTest)
~~~

### 결론 및 생각
 - StackView를 만들기 위한 boiler Plate Code가 줄었다
 - View를 하나만 만들면 되니 관리하기 더 수월해졌고, NSMutableAttributedString을 통해 Custom하기 쉬워졌다
 - StackView를 만들기 위한 코드는 줄었지만, Label을 만드는 코드가 늘었다.
