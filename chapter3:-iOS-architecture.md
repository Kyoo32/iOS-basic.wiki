#### 아이폰 운영체제, iOS Architecture layer
![snapz-pro-xscreensnapz001](https://cloud.githubusercontent.com/assets/7741862/14849393/b27ceb52-0cad-11e6-8430-0f1c39496282.jpg)[출처](http://www.coderiddles.com/wp-content/uploads/2012/10/Snapz-Pro-XScreenSnapz001.jpg)
- 위층일수록 high-level, 아랫층일수록 low-level이다.
- 일반적으로 상위계층 프레임 워크를 사용하는 걸 권장한다.
    - 추상화되어, 하드웨어 상황을 고려하지 않아도 된다.
    - 코드양이 적어져 버그발생 확률이 낮아질수 있다.

#### 계층별 설명
* 코코아 터치
    - 주로 object-c로 개발되어있다.
    - OSX cocoa api기반으로, 모바일에 최적화 확장되었다.
    - 종류
        - UIKit Framework
        - Map Kit Framework
        - Push Notification Service
        - Message UI Framework
        - Address UI Framework
        - Game Kit Framework
        - iAD Framework
        - Event Kit Framework
        - Accounts Framework
        - Social Framework
        - Sprite Kit Framework
* iOS Media
    - 오디오, 비디오, 애니메이션 및 그래픽 관련 기능 제공
    - 종류
        - Core video Framework
        - Core text Framework
        - Image I/O Framework
        - Assets library Framework
        - Core Graphics Framework
        - Core Image Framework