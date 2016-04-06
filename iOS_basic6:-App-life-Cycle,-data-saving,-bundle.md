### App Life Cycle 관련 개념들
표 |
---|
Base App delegate with MVC |
Application life cycle|
Mode and State |
Data-saving |
Bundle |

#### Base App delegate with MVC
* ![screen shot 2016-04-06 at 20 24 51](https://cloud.githubusercontent.com/assets/7741862/14315208/d9a74452-fc36-11e5-83cf-fc1a96fe07bc.png)
* 앱 실행이 시작되면, UIApplication 객체가 main event loop를 돌린다.
   - 이 main event loop는 앱이 백그라운드 모드나 종료될 때까지 무한적으로 돈다.
   - iOS app은 멀티스레드 프로그램이 가능한데, main event loop가 main스레드를 사용한다.
   - 메인루프는 메인스레드에서 ui그리는 일 등을 한다.
   - 메인스레드는 queue를 가지고 있는데, 다른 스레드 작업이 필요하면 그 스레드가 enqueue하는 방식이 주로 사용된다.
   - 다른 스레드가 이벤트루프처럼 실행되는 경우도 있는데, enqueue방식을 권장한다.
   - 메인 이벤트 루프를 종료시키는 일은 지양된다.
* 현재 iOS앱은 multi-window를 지원한다.
   - uiwindow는 uiview를 상속했다.
   - 현재 앱당 윈도우는 하나이다.
   - uiwindow 상위에 uiscreen 객체가 있다.
   - uiscreen bounds로 디바이스가 사용가능한 화면을 구할 수 있다.



