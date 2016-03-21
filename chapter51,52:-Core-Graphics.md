#### Quartz
- 아이폰과 아이패드에서 제공되는 2차원 그래픽 엔진
- C기반 API
- 일반적으로 UIView에서 수행된다.


#### 그리기!
* 처음 뷰를 표시하거나 어떤 이벤트에 의해 뷰의 일부분이 다시 그려져야 할 때 drawRect 호출
- 수동적 방법으로, setNeedsDisplay / setNeedsDisplayInRect

#### graphic element
* point : (CGFloat x, CGFloaty) , 왼쪽 상단(0, 0)
* size : (CGFloat width, CGFloat height)
* rect : point + size
* SCALE FACTOR 

#### data-type
##### Context/CGContextRef

대부분의 quartz함수를 호출하기위해 graphic context를 인자로 넘겨야한다. 각 뷰는 콘텍스트를 가지고 있다. 콘텍스트 위에 드로잉이 수행된다.<br />CGContextRef graphics_context = UIGraphicsGetCurrentContext(); 

##### color: CGColorRef
- 드로잉에 사용되는 색상을 저장한다. 방법은 1.스페이스 정의 -> 2.컴포넌트 선택 -> 3.컬러타입 생성
- 1. CGColorSpaceRef colorspace = CGColorSpaceCreateDeviceRGB();
- **need CGColorSpaceRelease(colorspace);**
- 2. CGFloat components[] = {0.0, 0.0, 1.0 ,0.5};
- CGColorRef color = CGColorCreate(colorspace, components);
- **need CGColorRelease(color);**

##### color: UIKit의 UIColor활용
- 객체지향적
- convenience method 활용가능
    - [UIColor blueColor].CGColor;
 



