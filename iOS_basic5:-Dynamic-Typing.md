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
- 방법 : 구현 상속 / 인터페이스만 사용.
   - 구현 상속은 구현이 어렵고, 유연성이 떨어지기 때문에 권장하지 않는다.
- 카테고리는 제공된 데이터 타입클래스 모듈화에 많이 사용된다.
```objectc
//syntax
@interface NSString(MyString)
@end
//anonymous category
@interface MyCar()
- (BOOL)engineIsWorking;
@end
```

##### 델리게이션 
