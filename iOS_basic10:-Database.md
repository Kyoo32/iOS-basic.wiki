#### Database
* 살펴볼 개념

표|
---- |
DataStorage Options|
Core Data|
SQLite|

#### Database in Mobile
- 모바일 기기는 이동성이 없는 기기보다 i/o작업이 대체로 느리다
    - 사용자가 데이터를 수정하지 않는 서비스는 데이터 업데이트 시 파일 전체를 바꾸는 게 좋을 수 있다. 예)교통 앱

#### Data Storage Options
데이터 저장 형식은 크게 file/preferences/databases가 있다.
* file 사용 시 생각할 개념
    - xml/json/Data Structure/Cache
    - object
    - internal/external Storage
    - network
* Preferences 
    - key-value

#### Core Data [apple reference](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/CoreData/)
- 객체 데이터를 잘 보존해 준다
- 객체 데이터는 그래프 구조로 저장한다.
    - ![screen shot 2016-05-11 at 19 19 13](https://cloud.githubusercontent.com/assets/7741862/15178458/ad1b652c-17b0-11e6-9c45-c384ce535baf.png)
- file versioning이 가능하다
- predicate class를 사용한다
- 코어 데이터의 객체들은 NSManagedObject를 상속한다.
    - NSManagedObject는 주로 app delegate가 관리한다
    - 객체의 일대일, 일대다, 다대다 관계 모두 지원한다.
- 코어데이터는 메모리사용을 원활하게 사용하는 것이 맞다. 코어데이터는 데이터베이스 용도가 아니다.
    - 데이터는 storage에 저장할 수 있지만, 비동기일 수 있다.
- 코어데이터 아키텍쳐
    - ![screen shot 2016-05-11 at 19 19 22](https://cloud.githubusercontent.com/assets/7741862/15178460/aea57220-17b0-11e6-87a9-5ab83a47839c.png)
    - ![screen shot 2016-05-11 at 19 19 30](https://cloud.githubusercontent.com/assets/7741862/15178461/b095b1d0-17b0-11e6-8400-62cf40c1d541.png)





