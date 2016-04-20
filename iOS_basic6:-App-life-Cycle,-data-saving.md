### App Life Cycle 관련 개념들
표 |
---|
Base App delegate with MVC |
Application life cycle|
Mode and State |
Data-saving |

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

#### Application life cycle
* ![screen shot 2016-04-06 at 20 25 00](https://cloud.githubusercontent.com/assets/7741862/14315209/d9cd67a4-fc36-11e5-818a-63bc18a40305.png)
* app life cycle은 간단히 말해, 실행 -> 메인루프 + 이벤트들 -> 종료 이다.
* cycle에 맞게 app delegate protocol을 구현하면 된다.
    - ex) application:didfinishLaunchingWihtOptions

#### Mode and State
*![screen shot 2016-04-06 at 20 25 11](https://cloud.githubusercontent.com/assets/7741862/14315210/d9e3146e-fc36-11e5-8b88-8af09ea2185a.png)
* 모드로 not running, foreground, background가 있다.
    - not running은 앱을 사용하기 전
    - foreground는 앱이 화면을 차지한 상태에서 사용자가 사용하고 있을 때이다.
    - background는 앱이 화면에서 보이지 않는 상태이다. 
         - 이 모드에서 앱은 자신의 상태를 알 수 없다.
         - 대신 os가 앱의 상태를 확인, 관리하며, 메모리가 부족할 경우 앱을 종료시킨다.
* 상태로 not running, foreground-active, foreground-inactive, background-running, background-suspend가 있다.
* '실행 -> 메인루프 + 이벤트들 -> 종료'에 맞춰 설명해보려 한다.
    - 실행이 되면 not running에서 foreground-active
    - 이벤트가 발생하면 foreground-active에서 foreground-inactive가 될 수 있다. ex) alert
    - 홈버튼을 누르면 foreground-inactive에서 background-running/background-suspend
* background-running
    - os가 실행한다. 
    - 배터리 이슈가 있을 수 있다.
    - voip, music, navigation앱 등
    - alarm류 앱은 mute music와 같이 구현
* 상태에 맞게 앱 델리게이트를 구현해야 한다.
    - ex)applicationWillResignActive:, applicationDidEnterBackground:, applicationWiilTerminate: 
    - ![screen shot 2016-04-06 at 20 25 27](https://cloud.githubusercontent.com/assets/7741862/14315211/d9e592d4-fc36-11e5-9d6f-1a3d17ef2b32.png)

##### the life-cycle example of master-detail with MVC
![mvc](https://cloud.githubusercontent.com/assets/7741862/14667472/720da572-071a-11e6-9ad7-0583b0a19baf.png)

#### Data-saving
* 앱의 성격과 상태에 맞게 데이터를 저장해야 한다.
* iOS에서 데이터를 저장하는 방법으로 아래항목을 포함한 여러 방법이 있다.
    - property list(plist)
    - server/cloud
    - archives
    - sqlite
    - custom file
    - coreData
    - Realm

