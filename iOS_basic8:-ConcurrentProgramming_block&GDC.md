### Concurrent Programming
* 살펴볼 개념<br />

table of contents |
---|
Concurrent programming|
block|
GDC|
queue|

#### Concurrent programming
- concurrent programming : Concurrent computing is a form of computing in which several computations are executing during overlapping time periods. [more in wiki](https://en.wikipedia.org/wiki/Concurrent_computing), [concurrency v.s. parallel](http://cs.stackexchange.com/questions/19987/difference-between-parallel-and-concurrent-programming)
* 스레드 간의 주요 활동
    - 스레드 간 메세지 전달하기
    - 백그라운드 스레드 깨우기
    - 스레드간 데이터 전달하기
- ios4 block 도입 전 후로 concurrent programming의 모습은 아래와 같다.
    - 전
        - ![screen shot 2016-04-25 at 15 29 51](https://cloud.githubusercontent.com/assets/7741862/14775659/b41e239e-0afb-11e6-8963-af0a3f2da9c5.png)
    - 후
       - ![screen shot 2016-04-25 at 15 31 20](https://cloud.githubusercontent.com/assets/7741862/14775663/b834a99e-0afb-11e6-827c-c90003b40bba.png)
    - cpu발전 속도가 완만해 지면서, 코어갯수를 늘이는 방법도 한계에 이르렀다.
    - 더 빠른 프로그램 처리를 위해, 프로그램을 쪼개어 작성하는 방법이 발전했다. : 스레드 -> 클로져/함수
- ios concurrent programming
    - 장점
       - Ui를 메인스레드가 담당하고, 이 외는 다른 스레드가 처리하면서 반응성을 향상시킨다.
       - 빠른 처리
    - 어려움
       - 구현이 복잡해진다.
    - ios는 concurrent programming을 위해 block과 GDC를 제공한다.
        - block, GDC stack
            - 
![screen shot 2016-04-25 at 15 31 41](https://cloud.githubusercontent.com/assets/7741862/14776741/57f43d76-0b03-11e6-9d70-3f4a7fb09953.png)

#### block
- **block단위 스케줄링이 가능해진다.**
- **object 이다.**
- 기본적으로 순수함수이다. : value copy
    - 변수 앞에 __block를 붙이면 reference참조
- 스레드를 선택할 수 있다.
- 큐에 순서대로 들어간다.
- 문법 : lambda expression
    - ![screen shot 2016-04-25 at 16 33 14](https://cloud.githubusercontent.com/assets/7741862/14776762/6ee22804-0b03-11e6-8135-9c622cabf6ef.png)
- Synchronous execution/Async- , callback, lockless execusion 모두 가능
    - Synchronous execution
         - ![screen shot 2016-04-25 at 16 38 56](https://cloud.githubusercontent.com/assets/7741862/14776881/52eb51ba-0b04-11e6-96ef-78dd86088b25.png)
    - Asynchronous execution
         - ![screen shot 2016-04-25 at 16 39 18](https://cloud.githubusercontent.com/assets/7741862/14776883/551feaea-0b04-11e6-97f3-c4eb32837684.png)
    - Callback execution
         - ![screen shot 2016-04-25 at 16 39 12](https://cloud.githubusercontent.com/assets/7741862/14776887/57c158a6-0b04-11e6-87d2-f27f9f4f65d5.png)
    - Lockless execution
        - 
![screen shot 2016-04-25 at 16 39 25](https://cloud.githubusercontent.com/assets/7741862/14776877/50ea8b88-0b04-11e6-875f-60a468bed4cb.png) 

#### GCD
- GCD는 애플이 제공하는 요소로, 블록단위의 작업을 처리한다. (스레드는 운영체제가 관리)
- GCD는 세가지 요소로 이루어진다. Queues, Event Source, Thread Pool
    - ![screen shot 2016-04-25 at 16 55 45](https://cloud.githubusercontent.com/assets/7741862/14777228/c16fa2ba-0b06-11e6-88c7-e374a3ce9079.png)
    - 장점
        - ![screen shot 2016-04-25 at 16 55 30](https://cloud.githubusercontent.com/assets/7741862/14777230/c2d27402-0b06-11e6-9f9c-600f9a934786.png)
    - 호환성
        - ![screen shot 2016-04-25 at 16 55 25](https://cloud.githubusercontent.com/assets/7741862/14777232/c49a48be-0b06-11e6-8aee-cd1d58742a2c.png)
    - 패턴
        - ![screen shot 2016-04-25 at 16 57 57](https://cloud.githubusercontent.com/assets/7741862/14777259/ec0b2d46-0b06-11e6-8925-f7557408ab4e.png)
        - ![screen shot 2016-04-25 at 16 58 04](https://cloud.githubusercontent.com/assets/7741862/14777260/ee38efd6-0b06-11e6-8534-6f359ccd3245.png)

#### Queue
* type
    - ![screen shot 2016-04-25 at 17 13 01](https://cloud.githubusercontent.com/assets/7741862/14777593/15e02110-0b09-11e6-83d7-8e508e6ea4ce.png)
* serialization v.s. concurrency
    - ![screen shot 2016-04-25 at 17 13 09](https://cloud.githubusercontent.com/assets/7741862/14777594/173e5036-0b09-11e6-873f-699bdc6c6fef.png)
    - ![screen shot 2016-04-25 at 17 13 15](https://cloud.githubusercontent.com/assets/7741862/14777597/18b11048-0b09-11e6-9d52-254e1438022b.png)
* API
    - ![screen shot 2016-04-25 at 17 13 30](https://cloud.githubusercontent.com/assets/7741862/14777611/266b32a4-0b09-11e6-929a-9ac2299d16d2.png)
    - ![screen shot 2016-04-25 at 17 13 23](https://cloud.githubusercontent.com/assets/7741862/14777604/2043beb4-0b09-11e6-8191-1c731e84e6c5.png)