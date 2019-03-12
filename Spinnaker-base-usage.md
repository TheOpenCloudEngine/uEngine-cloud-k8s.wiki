스피니커의 파이프 라인을 생성하여 기본적인 DEV 환경에서 PROD 환경으로 배포하는 방법을 살펴본다.  
이미지 위주로 진행을 하고, 자세한 내용은 [참고화면](https://content.pivotal.io/blog/deploying-software-on-pks-creating-a-continuous-delivery-pipeline-with-spinnaker) 에서 참고바란다.  

> DEV 클러스터는 EKS 이고,  
> PROD 클러스터는 KOPS 로 만든 클러스터이다.  


### # 최초로 Application 을 생성한다.
devops 라는 어플리케이션 생성

### # 파이프 라인 텝으로 가서 파이프 라인을 생성한다.  
#### 1) 최초 생성시에 configuration 이 생성되는데, 여기서 docker 파일이 새로이 올라왔을때 자동으로 파이프라인이 시작하도록 Automated Triggers 를 설정한다.  
<img width="883" alt="스크린샷 2019-03-11 오후 3 17 41" src="https://user-images.githubusercontent.com/3138379/54106546-e518f500-4419-11e9-87d9-fcea0231a852.png">  


#### 2) add-stage 를 선택하여 Deploy-dev 를 생성한다.  
v2로 만들었기때문에 Type 은 Deploy(manifest) 방식으로 설정을 하고  
Deployment 를 생성하는 yaml 파일을 적용하였다.  

<img width="1218" alt="스크린샷 2019-03-11 오후 3 21 29" src="https://user-images.githubusercontent.com/3138379/54106545-e518f500-4419-11e9-8369-f86ab9c76edf.png">  


#### 3) add-stage 를 선택하여 Manual Judgment 를 생성한다.  
Manual Judgment 는 관리자가 다음으로 진행 할지 여부를 선택하는 화면이다.  
Instructions 에 질문을 적고, Judgment Inputs 에는 별다른 값을 안넣어도, 기본 두개 옵션이 생성된다.  

<img width="1242" alt="스크린샷 2019-03-11 오후 3 23 50" src="https://user-images.githubusercontent.com/3138379/54106544-e4805e80-4419-11e9-8cd3-d6c66e0d300d.png">  


#### 4) add-stage 를 선택하여 Deploy-prod 를 생성한다.  
PROD 는 v1 으로 설정되어있는 cluster 이기때문에 Type 은 Deploy 로 설정을 한다.  
V1 방식은 2)번항목처럼 yaml 파일을 넣지 않고, UI 로 Cluster 를 만드는 방식이다.  

<img width="1304" alt="스크린샷 2019-03-11 오후 3 25 23" src="https://user-images.githubusercontent.com/3138379/54106542-e4805e80-4419-11e9-9b46-a3093670391c.png">

위의 화면처럼 이미지를 선택하고, 배포 방식을 선택한다.  

<img width="643" alt="스크린샷 2019-03-11 오후 3 25 44" src="https://user-images.githubusercontent.com/3138379/54106540-e4805e80-4419-11e9-9df3-d6aa339e0f20.png">  

port 와 probe 까지 모두 등록하여 준다.  

<img width="1206" alt="스크린샷 2019-03-11 오후 3 25 53" src="https://user-images.githubusercontent.com/3138379/54106539-e4805e80-4419-11e9-8aa9-e5d893038b1b.png">  


#### 5) 파이프라인을 저장 한 후에 정상적으로 작동하는지 확인을 위하여 Start Manaual Execution 버튼을 누른다.  

<img width="996" alt="스크린샷 2019-03-11 오후 3 26 58" src="https://user-images.githubusercontent.com/3138379/54106538-e3e7c800-4419-11e9-91f5-6d3788b57848.png">  


#### 6) 두개의 클러스터에 정상적으로 pod 들이 배포되는지 확인을 한다.  

<img width="1136" alt="스크린샷 2019-03-11 오후 3 30 14" src="https://user-images.githubusercontent.com/3138379/54106537-e3e7c800-4419-11e9-8e4e-bd7d9eea2e58.png">   

Manual Judgment 모습  


<img width="1136" alt="스크린샷 2019-03-11 오후 3 30 22" src="https://user-images.githubusercontent.com/3138379/54106536-e3e7c800-4419-11e9-8b15-b93642600258.png">   

pod 배포된 모습  
