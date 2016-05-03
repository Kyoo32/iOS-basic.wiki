### Multi Touch Event
* 살펴볼 개념들

개념 목록 |
----- |
Responder chain|
UITouch|
Gesture Recognizer|
Motion Event |

#### Responder chain
iOS의 UIResponder클래스는 이벤트를 처리하기 위해 만들어졌다. 하위클래스로 UIView가 있다. UIView는 responder덕분에 이벤트처리를 하고 있는 것이다!(ㅋㅋㅋ) [참고 애플 문서](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html)
* view hierarchy
    - ![screen shot 2016-05-03 at 21 56 53](https://cloud.githubusercontent.com/assets/7741862/14984009/8373df0a-117b-11e6-88f4-39c1be30c5bb.png)<br />

UIResponder는 이벤트 포워딩을 한다. 이 과정에서 보이는 형태를 responder chain이라 한다.
* event forwarding
    - ![screen shot 2016-05-03 at 21 57 01](https://cloud.githubusercontent.com/assets/7741862/14984012/837d1c00-117b-11e6-87d7-4fc9b5a734af.png)
* responder chain
    - ![screen shot 2016-05-03 at 22 15 33](https://cloud.githubusercontent.com/assets/7741862/14984250/ad4ee346-117c-11e6-9bb0-37167b1aecec.png)
    - ![screen shot 2016-05-03 at 22 15 42](https://cloud.githubusercontent.com/assets/7741862/14984251/ad580340-117c-11e6-9230-2e973269b1fc.png)


