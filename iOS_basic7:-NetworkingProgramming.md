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
iOS는 크게 4가지 네크워크 프로그래밍 API 



