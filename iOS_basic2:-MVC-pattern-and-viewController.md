### MVC
기본 패턴 
* MVC in iOS<br />
![screen shot 2016-03-14 at 19 57 28](https://cloud.githubusercontent.com/assets/7741862/13742429/0b4064aa-ea1f-11e5-917a-8f6022c2e3d4.png)
* MVC with model<br />
![screen shot 2016-03-14 at 19 57 42](https://cloud.githubusercontent.com/assets/7741862/13742431/0bea230a-ea1f-11e5-8b44-d93eb65b8060.png)

#### processing
    * first-responder
        - get a object popped just before.
        - must exist for events to play
    * Interface Builder 기준일 때
        - IBOutlet, IBaction 필요
        - 컨트롤러 기준일 때 코딩으로 하는 방법도 있음: 인스턴트를 알고 있으면 됨

#### view Controller
    - one c  one scene
    - change between scenes : segue
    - viewController container : contain several viewControllers
    - overriding - should call super.
    - viewDidLoad - called just once
    - others - can be called several times
    - segue : push or pop(in nav), present and dismiss(in modal)

##### view controller 사이에서 데이터 전달하는 방법
1.IBAction 이용
```objectc
- (IBAction)randomButtonTouched:(id)sender {
    DetailViewController *detailVC = [self.storyboard instantiateViewControllerWithIdentifier:@"DetailViewController"];
    //dictionary 전달
    [self.navigationController pushViewController:detailVC animated:YES];
}
```
2.segue 사용
```objectc
- (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender {
    if ([segue.identifier isEqualToString:@"detailSegue"]) {
        DetailViewController *detailVC = (DetailViewController*)segue.destinationViewController;
        //dictionary 전달
    }
}
```
#### utility
    - uiview -> controller/not : element / view(allows event/ not, so use gesture)
    - if want customise, use viewController rather than nav, table, collection vc...
