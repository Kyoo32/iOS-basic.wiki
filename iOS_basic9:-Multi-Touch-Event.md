### Multi Touch Event
* 살펴볼 개념들

개념 목록 |
----- |
Responder chain|
UITouch|
Gesture Recognizer|
Motion Event|

#### Responder chain
iOS의 UIResponder클래스는 이벤트를 처리하기 위해 만들어졌다. 하위클래스로 UIView가 있다. UIView는 responder덕분에 이벤트처리를 하고 있는 것이다! ([참고 애플 문서] (https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIResponder_Class/index.html)) 이벤트는 크게 모션 이벤트와 터치 이벤트가 있다.
* view hierarchy
    - ![screen shot 2016-05-03 at 21 56 53](https://cloud.githubusercontent.com/assets/7741862/14984009/8373df0a-117b-11e6-88f4-39c1be30c5bb.png)<br />

UIResponder는 이벤트 포워딩을 한다. 이 과정에서 보이는 형태를 responder chain이라 한다.
* event forwarding
    - ![screen shot 2016-05-03 at 21 57 01](https://cloud.githubusercontent.com/assets/7741862/14984012/837d1c00-117b-11e6-87d7-4fc9b5a734af.png)
* responder chain
    - ![screen shot 2016-05-03 at 22 15 33](https://cloud.githubusercontent.com/assets/7741862/14984250/ad4ee346-117c-11e6-9bb0-37167b1aecec.png)
    - ![screen shot 2016-05-03 at 22 15 42](https://cloud.githubusercontent.com/assets/7741862/14984251/ad580340-117c-11e6-9230-2e973269b1fc.png)
* 이벤트가 발생했을 때, 체인을 따라가며 이벤트 처리를 해줄 객체를 찾는 것이다.

#### UITouch
* 터치이벤트 처리 과정
    - ![screen shot 2016-05-03 at 21 57 13](https://cloud.githubusercontent.com/assets/7741862/14984010/83759f52-117b-11e6-88d9-79ee9260a47e.png)
    - ![screen shot 2016-05-03 at 21 57 21](https://cloud.githubusercontent.com/assets/7741862/14984013/837ecfbe-117b-11e6-8fce-3fa40bde12db.png)
    - ![screen shot 2016-05-03 at 21 57 28](https://cloud.githubusercontent.com/assets/7741862/14984011/837ca784-117b-11e6-9df5-929606181b6a.png)
    - ![screen shot 2016-05-03 at 21 57 40](https://cloud.githubusercontent.com/assets/7741862/14984014/8387a0a8-117b-11e6-83c6-79337cbe9a9b.png)
    - 이벤트가 취소 될 경우, 예) 전화나 문자가 올 때 ![screen shot 2016-05-03 at 21 57 51](https://cloud.githubusercontent.com/assets/7741862/14984015/839d3ca6-117b-11e6-8e55-87c732ab5376.png)
* UIApplication(main loop, main thread 전제)객체는 이벤트가 발생 했을 때 **hit-test view**를 찾는다.
    - hit test view에서 적절한 매소드가 실행된다.
        - (void)touchesBegin:(NSSet *)touches withEvent(UIEvent *)event;
        - (void)touchesMoved:(NSSet *)touches withEvent(UIEvent *)event;
        - (void)touchesEnded:(NSSet *)touches withEvent(UIEvent *)event;
        - (void)touchesCancelled:(NSSet *)touches withEvent(UIEvent *)event;
 
#### Gesture Recognizer
터치 이벤트 처리를 위해 만들어진 클래스이다. UITouch클래스보다 이벤트처리를 더 모듈화해 처리한다. 이 클래스 사용을 권장한다.<br />
- regonizer의 state(상태)에 맞춰 touch관련 메소드를 사용한다.
- target-action패턴을 사용한다.
    - ![screen shot 2016-05-03 at 22 30 31](https://cloud.githubusercontent.com/assets/7741862/14984635/abbd79c8-117e-11e6-9d6c-6986a209adcd.png)

### 좋은 소스 코드
- 이벤트 취소 메소드는 반드시 구현
- 이벤트를 뷰, 뷰컨트롤러, 리스폰더에서 처리할 경우 슈퍼클래스의 메소드를 부르지 않는다. 또한 모든 이벤트 메소드를 구현한다.
- 반면 UIKit의 클래스에서 이벤트를 처리할 경우, 모든 이벤트메소드를 구현할 필요는 없지만, 슈퍼클래스 메소드를 반드시 불러야 한다.
- 터치이벤트 처리에서 올림/내림/반올림을 사용하지 않는다. 기기에 따라 정확성이 떨어진다.


#### Motion Event
모션 이벤트는 기기의 삼차원 정보를 감지하는 이벤트이다. 기기 흔들기 같은 모션이 있다.

