#### preview - UIImagePickerController
* 사진, 비디오 기능 제공
* 카메라 롤, 포토 라이브러리 접근
* 사진, 동영상 촬영, 저장 가능

#### initialisation
```objectc
UIImagePickerController *imagePicker = [[UIImagePickerController alloc]init];

imagePicker.delegate = self;
imagePicker.sourceType = UIImagePickerControllerSourceTypeCamera;

imagePicker.mediaTypes = [NSArray arrayWithObjects: (NSString*)kUTTypeImage, (NSString*) kUTTypeMovie, nil];

imagePicker.allowsEditing =YES;

[self presentModalViewController: imagePicker animated: YES];
```

#### mediaType 
- 애플리케이션에서 처리할 미디어형태
- 사진/동영상
- kUTTypeImage, kUTTypeMovie in <MobileCoreServices/MobileCoreServices.h>

#### delegate in this controller
- 사용자가 사진을 찍거나, 동영상을 촬영하거나, 라이브러리를 선택하는 이벤트를 발생시켰을 때, 이를 애플리게이션에 알리고 reaction해야 한다. 
- 미디어 선택 혹은 생성 : didFinishPickingMediaWithInfo => 뷰 컨트롤러 선택취소
    - media info(NSDictionary key)
        - UIImagePickerControllerMediaType : kUTTypeImage or kUTTypeMovie
        - UIImagePickerControllerOriginalImage
        - UIImagePickerControllerEditedImage
        - UIImagePickerControllerMediaURL -> 라이브러리 저장 / 표시 / 동영상 재생
- 취소 : imagePickerControllerDidCancel => 뷰 컨트롤러 선택취소

#### 기기간 차이 방어코드
카메라/ 카메라 롤/ 포토 라이브러리 지원 여부 체크
- isSourceTypeAvailable : UIImagePickerControllerSourceTypeCamera / UIImagePickerControllerSourceTypeSavedPhotosAlbum / UIImagePickerControllerSourceTypePhotoLibrary

#### 사용자가 새로운 미디어 생성시 
애플리케이션은 전달받은 미디어를 라이브러리에 저장해야 한다.
```objectc
//for photos
UIImageWriteToSavedPhotosAlbum(image, self, @selector(image:finishedSavingWithError:contextInfo:), nil);

//for video
if(UIVideoAtPathIsCompatibleWithSavedPhotosAlbum(videoPath){
UISaveVideoAtPathToSavedPhotosAlbum(videoPath, self, @selector(video:finishedSavingWithError:contextInfo:), nil);

//after saving regardless of success
-(void)image:(UIImage*)image finishedSavingWithError:(NSError*) error contextInfo:(void*)contextInfo{
if(error){
UIAlertView *alert = [[UIAlertView alloc] initWithTitle : @"Save failed" message : @"Failed to save image/video" delegate : nil cancelButtonTitle : @"Ok" otherButtonTitles: nil];
[alert show];
}
```
