#### iCloud
table of contents|
----|
iCloud에 대한 전반적인 이해|
UIDocument Class|
iCloud사용 가이드라인|
Key-Value Data 동기화|

##### iCloud에 대한 전반적인 이해
essential book7 기준 버전의 iOS SDK는 iCloud Document Storage와 iCloud Key-Value Data Storage 두가지 형태의 iCloud 기반 저장소를 지원한다.
* iCloud Document Storage
    - 사용자 기기의 데이터 파일과 문서를 iCloud에 저장하는 일
    - 한번 저장된 파일은 사용자의 iCloud계정을 사용하는 다른 기기나 플랫폼에서 사용할 수 있다.
* iCloud Key-Value Data Storage
    - 클라우드에 저장되는 작은 양의 데이터를 키/밸류 형식으로 패키징되도록 함
    - 여러 디바이스들에 설치된 동일한 애플리케이션에 대한 사용자의 설정과 상태를 동기화하는 방법을 제공한다.
        - 예) 게임 내 현재 위지와 지금까지의 점수를 모든 기기에서 동기화
* iCloud 사용하기 위해
     - project -> Capabilities -> iCloud on -> provisioning profile 설정
     - 완료되면, .entitlement파일이 생성되며, 이 파일은 컴파일 시 포함되어야 한다.
     - 실제 기기 디스크에서는 /private/var/mobile/Library/Moblie Documents/ubiquity container id/ 하위에 파일이 생성된다.

##### UIDocument Class
* UIDocument Class는 문서와 내용을 쉽게 생성하고 관리하기 위한 방법을 제공한다.
* 생성 목적은 iCloud에 파일을 저장하는 것을 쉽게 하기 위함이다.
* 이 외에도, 로컬 파일 시스템에서 백그라운드 큐를 이용해 비동기적으로 파일 읽고 쓰기, 주로 iCloud에서 파일 버전이 충돌되었을 때 처리하기, 자동 문서 저장 기능을 제공한다.
* 추상 클래스이므로 서브클래스를 만들고 contentsForType:error; , loadFromContents:ofType:error:메소드를 오버라이드 해야한다.
    - contentsForType:error; : 데이터가 쓰일 때 UIDocument 서브클래스에 의해 호출된다. 사용될 데이터를 수집해, NSData나 NSFileWrapper객체로 리턴한다.
        - saveToURL: 새로운 데이터를 저장할 때 쓰이는데, contentsForType:error를 자동으로 호출한다.
    - loadFromContents:ofType:error: : 데이터가 읽힐 때 UIDocument 서브클래스에 의해 호출된다. 읽혀진 내용을 애플리케이션 데이터 모델에 로드한다.

##### iCloud사용 가이드라인
* 애플리케이션은 iCloud의 적절한 entitlement file을 가지고 있고, 저장소가 활성화된 프로비저닝 프로파일과 연결돼 있어야 한다.
* iCloud 과거 문서를 사용할 때, 절대경로로 탐색하지 않고, 문서이름 검색결과를 사용해야 한다.
* iCloud는 Document 하위에 저장한다.
* 필요 요소
    - NSURL : iCloud 주소 저장
    - NSMetadataQuery : 문서 검색
        - 매서드 안에 선언할 경우, 검색 전에 release될 수 있으니 주의
        - 옵저버패턴을 활용해, 검색 완료를 알려준다
* 시뮬레이터에서
    - 설정 > iCloud on > document&data on
    - iCloud 계정 입력







