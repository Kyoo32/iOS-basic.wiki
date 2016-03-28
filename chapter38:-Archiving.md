#### Archiving 소개
- 객체를 파일에 쓸 수 있는 형태로 인코딩한다. 이후 앱 실행 시 파일을 디코드 하여 객체로 재구성한다. 자바의 직렬화와 비슷하다.
- NSKeyedArchiver, NSKeyedUnarchiver 클래스 사용(binary property로 인코딩)

* 특징
    - 데이터를 영구적으로 저장하는 방법 중 하나
    - 상대적으로 객체 지향적이다.

##### 동작흐름

1. 앱이나 해당 뷰 시작 시 아카이브 파일 존재 확인, 존재시 언아카이빙.
    - 보통 viewDidLoad에서 확인
    - 사용하는 메소드: NSFileManager의 fileExistsAtPath, NSKeyedUnarchiver의 unarchiveObject류
2. 데이터 아카이빙
    - 사용하는 메소드: NSKeyedArchiver의 archive류

