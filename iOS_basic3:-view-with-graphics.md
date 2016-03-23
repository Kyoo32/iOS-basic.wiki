* Core Graphics, CG
* iOS uses Quartz
    - ![quartz](https://cloud.githubusercontent.com/assets/7741862/13917910/3c528a22-efa7-11e5-9f6f-368309df8cee.png)
* CGtype <-> UIKit type : need bridge
    - ![datamapping](https://cloud.githubusercontent.com/assets/7741862/13917909/3c484ae4-efa7-11e5-8005-36d4096724f8.png)
* iOS uses quadrant 4
    - ![cooridinate](https://cloud.githubusercontent.com/assets/7741862/13917908/3c47725e-efa7-11e5-8168-f94daff49223.png)

#### Core Graphics element
* frame v.s. bound
- frame has an original point and size
- bound is like a viewport, pivot is superview as auto-layout
    - ![framev s bound](https://cloud.githubusercontent.com/assets/7741862/13917911/3c595028-efa7-11e5-956a-8e512921aeb4.png)

* 참고 메서드
    - initWithCoder : 하드코딩이 필요한 초기화! / 자매품 :initWithFrame  
    - awakeFromNib : 사진 등 리소스를 캐싱(?)해 놓는다. 



