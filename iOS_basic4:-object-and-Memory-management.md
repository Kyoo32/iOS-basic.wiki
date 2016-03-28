#### Memory 관리를 위해 알아야 할 개념
표|
----|
객체의 identity와 equality|
shallow copy와 deep copy|
Ownership와 Reference|
Manual Reference Count와 Automatic Reference Count|

##### 객체의 identity와 equality
* equality
    - 두 객체가 같은 클래스, 같은 맴버 값을 가지고 있을 때
    - 클래스 종류 확인 : is(Kind/Member/Subclass)OfClass 류로 확인 
    - 커스텀 클래스 구현시 : isEqualTo 오버라이드 필요
* identity
    - equality + instance address 까지 같을 때
    - String Interning : NSString을 literal로 선언하면 하나의 주소만 같게 되는데, 이는 string이 전역메모리에 생성되기 때문.

##### shallow copy와 deep copy
- 대부분의 컬렉션은 얕은 복사가 된다.
* shallow copy
    - ![screen shot 2016-03-28 at 21 01 34](https://cloud.githubusercontent.com/assets/7741862/14077622/5139ac3c-f528-11e5-880c-f41fe2438994.png)
    - 최상위 객체만 새로 생성되고, 객체 안 맴버들은 복사되지 않고 참조한다.
* deep copy
    - 최상위 객체와 객체 안 맴버까지 복사된다.
- 깊은 복사는 참조싸이클이 생길 수 있다. 참조싸이클을 피하고 싶다면, archive를 한다.
- dictionary의 key는 깊은 복사가 되기 때문에, identity는 항상 변화한다. 따라서 hash매소드로 equality를 증명해야한다. 

#### Memory overview
* ![screen shot 2016-03-28 at 21 07 31](https://cloud.githubusercontent.com/assets/7741862/14077685/32a146a8-f529-11e5-8eb9-4bf6e81f64fb.png)
    - iOS는 백그라운드 기능이 memory의 반을 사용한다
* ![screen shot 2016-03-28 at 21 07 38](https://cloud.githubusercontent.com/assets/7741862/14077686/342dd45a-f529-11e5-98fc-a09c758d3185.png)
    - 일정 수준 이상 메모리를 사용하면 경고를 보내기 시작하고, 계속 진행되면 강제로 백그라운드 앱을 종료시킨다.
* ![screen shot 2016-03-28 at 21 07 43](https://cloud.githubusercontent.com/assets/7741862/14077687/3556786e-f529-11e5-9d7a-9c8b387c6764.png)


##### Ownership와 Reference
object-c는 Dangling pointer를 방지하기 위해, 객체 소유권(ownership)을 명시적으로 관리할 필요가 있다.<br />
객체를 처음 만든 객체가 객체 소유권을 가지고 있다.<br />
이미 만들어진 객체를 참조하는 객체는 참조만 가지고 있다.

##### Manual Reference Count와 Automatic Reference Count
[mamamoo's note](https://github.com/Mamamoo-iOS/study/wiki/memory-management)