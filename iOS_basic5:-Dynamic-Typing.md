#### iOS Dynamic Typing의 종류
표 |
--- |
카테고리 |
델리게이션 |
프로토콜 |
 
##### 카테고리
- ![screen shot 2016-04-04 at 21 12 06](https://cloud.githubusercontent.com/assets/7741862/14247592/20034038-faaa-11e5-8f1a-231b6833164b.png) 출처 : http://rypress.com/tutorials/objective-c/categories
- 카테고리는 하나의 클래스를 여러 모듈로 구현하여 사용하게 한다.
- 기본 클래스에 코드가 추가되지 않는다.
- 방법 : 구현 상속 / 인터페이스 상속### 
   - 구현 상속은 구현이 어렵고, 유연성이 떨어지기 때문에 권장하지 않는다.
- 카테고리는 제공된 데이터 타입클래스 모듈화에 많이 사용된다.
```objectc
//syntax : "( )"
@interface NSString(MyString)
@end
//anonymous category
@interface MyCar()
- (BOOL)engineIsWorking;
@end
```

##### 델리게이션과 프로토콜
- 델리게이션의 기능은 callback함수와 같다.
- callback함수의 기능은 함수하나라면, 델리게이션은 함수간의 관계도 설정할수 있다. 
- 델리게이트의 구현목록이 프로토콜이다.
- 프로토콜은 연관 있는 프로퍼티와 메소드를 하나의 클래스에 묶어놓은 것으로, 모든 클래스가 사용할 수 있다.
- 프로토콜은 수평적 관계를 가지는 클래스를 만들어내는 것이다.
- 델리게이션은 내부적으로 notification을 사용한다.
- ![screen shot 2016-04-04 at 21 21 00](https://cloud.githubusercontent.com/assets/7741862/14247731/294f6ec2-faab-11e5-8f03-a988729b45e7.png) 출처 : 
http://rypress.com/tutorials/objective-c/protocols
```objectc
///syntax : "< >"
@interface DataController : NSObject <UITableViewDataSource>
@end
```


