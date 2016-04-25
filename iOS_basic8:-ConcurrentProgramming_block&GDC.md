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


