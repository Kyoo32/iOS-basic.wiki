### Object-C 
c + object-oriented<br />
* term in java and object-c  <br />
![](https://cloud.githubusercontent.com/assets/7741862/13741637/a9bb2c0a-ea1a-11e5-9422-5cfcdbc90fdc.png)

#### foundation
* 종류<br />
![foundation](https://cloud.githubusercontent.com/assets/7741862/13741870/03cc7d38-ea1c-11e5-8927-64a8047d42ef.png)
    * all can be mutable/immutable
    * 자동 retain/release. 객체사라짐을 방지하기 위해 콜렉션에 답아놓기도
    * iteration, sorting, filtering
    - array
        - linked-list처럼 구현되어 있음
        - 순서
        - (new)
```objectc
NSArray *car;
car = @[@"Chevy", @"BMW", @"Toyota"];
NSString *firstCar = car[0];
car[1] = @"Volvo"; //IMMUTALBE
//if want immutable, use below
NSMutableArray *carM =  [@[@"Chevy", @"BMW", @"Toyota"]] mutableCopy];
```
<br />
- dictionary
    - general 가능. 기본은 id타입
    - (new)
```objectc
NSDictionary *bookListing = {key1 : object1, key2 : object2, key3 : object3 };
bookObject = bookListing[key1];
bookListing[key2] = newBookObject; 
//automatically mutable.
```
- set
    - 중복여부, 포함여부 확인
- string
    - compare, search, convert Encodings
    - @“~” : static
-NSData
    - binary data
    - contains null.
    - File = url = directory : diff in just prefix.
#### NSNumber, NSValue , sort of NSint, NSNull
- NSValue is a wrapper class, structure of object
- NSInt is compatible with the platform but int is not.
- NSNumber can be called like '@10'
    - (new)all type can be a NSNumber literal
```objectc
NSNumber *number;

number = @"A";//Character
number = @YES;//Boolean
number = @4321ul;//Unsigned Long
number = @1254.23;//float
number = @123;//Integer
number = @123.432;//Double
```
- NSNull is needed to make an empty instance.

#### Struct
- C type
- doesn’t use a pointer
- NSPoint, size, rect => CGPoint, size, rect(UIkit) : same function_format matter
    - NSMakePoint,...
    - NSStringFromCGPoint,...

### Xcode 개념 : target, project, workspace, scheme
* target v.s project <br />
![target project](https://cloud.githubusercontent.com/assets/7741862/13741864/f5173b8e-ea1b-11e5-935b-475f211ce567.png)
    * target : 빌드 환경, 단계, 규칙 등 

* workspace <br />
![xcode-workspace](https://cloud.githubusercontent.com/assets/7741862/13741724/17abacf8-ea1b-11e5-8566-c699367e6c09.png)
* scheme <br />
![xcode-scheme](https://cloud.githubusercontent.com/assets/7741862/13741723/15c6fc4e-ea1b-11e5-81f2-62916bbddb90.png)
    * scheme : action package
