#### SQLite
- iOS SDK는 SQLite를 기본으로 제공한다.
- 애플리케이션 안에서 SQLite라이브러리 함수를 이용해 데이터베이스를 사용한다. 따라서 별도의 디비 서버가 필요없다.
- C언어로 작성되었기 때문에, iOS에서 SQLite를 사용하기 위해서 C함수와 C데이터 구조를 사용해야 한다.
    - 예를들어, SQLite함수에 인자로 전달되는 NSString은 UTF8포맷으로 바꿔주어야 한다.
- 참고 : [SQLite](http://www.sqlite.org)

#### 주요 함수 (사용 순서대로) 
- sqlite3_open()
- sqlite3_prepare_v2()
- sqlite3_step()
- sqlite3_column_<type>()
- sqlite3_finalize()
- sqlite3_exec()
- sqlite3_close()
- [더보기](http://sqlite.org/c3ref/funclist.html)

#### SQLite 사용을 위해 해야할 Xcode build setting & import
build target -> build phrases -> link binary with libraries 
+ libsqlite3.*

SQlite를 사용하는 파일의 헤더에
```objectc
#import <sqlite3.h>
```
