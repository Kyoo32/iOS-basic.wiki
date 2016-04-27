#### 아이폰 운영체제, iOS Architecture layer
![snapz-pro-xscreensnapz001](https://cloud.githubusercontent.com/assets/7741862/14849393/b27ceb52-0cad-11e6-8430-0f1c39496282.jpg)[출처](http://www.coderiddles.com/wp-content/uploads/2012/10/Snapz-Pro-XScreenSnapz001.jpg)
![ios-layers](https://cloud.githubusercontent.com/assets/7741862/14849956/f053649e-0cb0-11e6-8cb0-a6e08bf8d78d.gif)[출처](http://www.thruzero.com/images/jcat3/resources/ios/ios-layers.gif)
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
        - Quartz Core Framework
        - OpenGL Framework
        - GL kit Framework
        - Newsstand Kit Framework
        - iOS audio Framework
        - AVFoundation Framework
        - Core Audio Framework
        - Open Audio Library
        - Media Player Framework
        - Core Midi Framework
* iOS Core Service
    - 상위계층의 기반이 되는 프레임워크를 제공한다.
    - 종류
        - Addressbook Framework
        - CFNetwork Framework
        - Core Data Framework
        - Core Foundation Framework
        - Core Media Framework
        - Core Telephony Framework
        - Event kit Framework
        - Foundation Framework
            - Core Location Framework
            - Mobile Core Service Framework
            - Store Kit Framework
            - SQLite Library
            - System Configuration Framework
            - Quick Look Framework
* iOS Core OS
    - 하드웨어와 바로 연결되어 있다.
    - 하위레벨 네트워킹, 외부 액세서리 접근, 메모리 관리, 파일 시스템 관리, 스레드 관리 등 기본적인 운영체제 서비스 접근도 제공한다.
    - 종류
        - Accelerate Framework
        - External Accessory Framework
        - Security Framework
        - LibSystem
        - Core bluetooth


