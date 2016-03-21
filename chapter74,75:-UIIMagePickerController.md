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

