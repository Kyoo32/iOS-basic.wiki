### Networking Programming
#### 알아야 할 개념
table of contents |
----- |
Mobile Challenges|
iOS network layer|
NSURLConnection |
CFSocketStream |

#### Mobile Challenges 
모바일은 데스트톱에 이동성이 추가된 기기이다. 모바일의 연결을 보장하기 위해 이동성과 관련된 이슈도 처리해야 한다.
* 이동성 관련 이슈
    * 다양한 인터페이스 : 이더넷, 와이파이, 셀룰러
        - 셀룰러 : 배터리와 데이터 추가 사용에 주의해야 한다
        - 와이파이 : 배터리 추가 사용을 신경 써야 한다.
    * 변화가능한 네트워크 환경 : 예) 와이파이존 in -> out
* Reachabiltity
네트워크 환경에 대한 정보들이 담겨있다. 네트워크 프로그래밍을 해야한다면, reachability를 활용하여 각 상황을 판단한 후,연결을 맺고 끊어야한다.
    * 연결 맺을 때<br />![screen shot 2016-04-20 at 17 20 52](https://cloud.githubusercontent.com/assets/7741862/14667895/7c5a208a-071c-11e6-9777-01e0327a346d.png)
    * 연결 끊을 때<br />![screen shot 2016-04-20 at 17 20 57](https://cloud.githubusercontent.com/assets/7741862/14667896/7e5446ea-071c-11e6-9b85-a290f4c1db0d.png)
* 기본적인 네트워크 이슈는 아래와 같다.<br />
![screen shot 2016-04-20 at 17 00 03](https://cloud.githubusercontent.com/assets/7741862/14668040/27a290bc-071d-11e6-832c-e17bc7ae49ce.png)

#### iOS network layer
iOS는 크게 4가지 종류의 네크워크 프로그래밍 API를 제공한다.<br />
![screen shot 2016-04-20 at 16 59 53](https://cloud.githubusercontent.com/assets/7741862/14668124/86b63504-071d-11e6-97ba-b6cbc613079a.png)

* Darwin
    - 오픈소스 프로젝트의 일환이다.
    - 커널 레벨에서 돌아간다. 따라서 성능이 가장 좋을 수 있다. 또한 크로스 플랫폼을 지원한다.
    - C API로 BSD socket, Bonjour를 사용한다.
    - 단점
        - WWAN Interface가 없음
        - 싱글 스레드를 사용해, Run loop integration이 좋지 않다. 

* CFNetwork
    - C API
    - WWAN interface 제공
    - 멀티스레드를 지원해, Run loop integration 처리를 잘한다.
    - protocols : bonjour/tcp/tls/ftp/http/https

* Foundation
    - object-c
    - 코코아 애플리케이션에 적합하다
    - protocols : bonjour/tcp/tls/ftp(get only)/http/https

#### NSURLConnection
![screen shot 2016-04-20 at 17 01 55](https://cloud.githubusercontent.com/assets/7741862/14668369/e86d0ede-071e-11e6-9192-81a61721def4.png) <br />
![screen shot 2016-04-20 at 17 41 18](https://cloud.githubusercontent.com/assets/7741862/14668419/26941694-071f-11e6-9258-5baaefbb10f2.png) <br />
![screen shot 2016-04-20 at 17 41 27](https://cloud.githubusercontent.com/assets/7741862/14668428/2a9cc704-071f-11e6-9c1b-77c92c5a10db.png)

* Timeout
상황에 따라 적절한 커넥션 유지 시간을 정해야 한다.

* NSURLSession<br />
connection 객체는 deprecated이다. session객체로 대체할 수 있다. 하위호환성을 위해, 두개의 객체 사용을 권장한다.
* (참고)url
    - protocol://(id,password@)host/subhost/queryparam
    - scheme:// [more](http://help.contrast.co/hc/en-us/articles/200865293-URL-Scheme-Intro-for-App-Developers)

#### CFSocketStream
[CFSockStream reference](https://developer.apple.com/library/ios/documentation/CoreFoundation/Reference/CFStreamConstants/)<br />
[stream programming reference](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Streams/Streams.html#//apple_ref/doc/uid/10000188-SW1)<br />
![screen shot 2016-04-20 at 17 02 09](https://cloud.githubusercontent.com/assets/7741862/14668372/e9f82158-071e-11e6-9849-db85ffc1fd7b.png) <br />
![screen shot 2016-04-20 at 17 46 41](https://cloud.githubusercontent.com/assets/7741862/14668572/00eccb92-0720-11e6-883a-cca402b3d33d.png)


