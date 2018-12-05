# json analysis

#### 저장된 인증서는 임의로 해시된 파일 이름을 가진 json파일로 저장된다.  
.  
![12](https://user-images.githubusercontent.com/44947647/49427783-9d197f00-f7e7-11e8-875c-ced8d0f55045.JPG)

#### json 파일을 열면 아래와 같은 코드로 구성 되어있다.  
.  
![13](https://user-images.githubusercontent.com/44947647/49427889-dd78fd00-f7e7-11e8-9657-6159b85f4e77.JPG)

#### 이 코드를 잘 살펴보면 아래와 같은 base64로 인코딩된 이미지 파일들이 들어있음을 알 수 있다.  
.  
![09](https://user-images.githubusercontent.com/44947647/49427953-1022f580-f7e8-11e8-9d8a-d9447ab8108f.JPG)
.  
.  
![10](https://user-images.githubusercontent.com/44947647/49428026-482a3880-f7e8-11e8-977b-8cc4bb7065cc.JPG)
.  
.  
![11](https://user-images.githubusercontent.com/44947647/49428032-4bbdbf80-f7e8-11e8-804a-c38be0a166c3.JPG)

#### 이 사진들을 디코딩 하면 아래의 사진 세 장을 얻을 수 있다.
.  
<img width="960" alt="16" src="https://user-images.githubusercontent.com/44947647/49428400-4dd44e00-f7e9-11e8-8f95-6bd5d4754022.png">
.  
.  
<img width="960" alt="14" src="https://user-images.githubusercontent.com/44947647/49428486-896f1800-f7e9-11e8-9e73-c94dff6d3f1b.png">
.  
.  
<img width="960" alt="15" src="https://user-images.githubusercontent.com/44947647/49428500-8f64f900-f7e9-11e8-96ac-3cb4bedb117a.png">

***
#### 이러한 정보를 담고 있는 json 파일이 파일이 블록 체인에 배치되고,
#### 인증서 자체 뿐만 아니라, 블록체인상에서 인증서 해시가 있는 위치까지 모두 공개되므로 투명성이 보장된다.




