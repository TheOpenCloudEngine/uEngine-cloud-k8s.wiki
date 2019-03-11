스피니커의 파이프 라인을 생성하여 기본적인 DEV 환경에서 PROD 환경으로 배포하는 방법을 살펴본다.  
이미지 위주로 진행을 하고, 자세한 내용은 [참고화면](https://content.pivotal.io/blog/deploying-software-on-pks-creating-a-continuous-delivery-pipeline-with-spinnaker) 에서 참고바란다.  

> DEV 클러스터는 EKS 이고,  
> PROD 클러스터는 KOPS 로 만든 클러스터이다.  


### # 최초로 Application 을 생성한다.
devops 라는 어플리케이션 생성

### # 파이프 라인 텝으로 가서 파이프 라인을 생성한다.  
1) 최초 생성시에 configuration 이 생성되는데, 여기서 docker 파일이 새로이 올라왔을때 자동으로 파이프라인이 시작하도록 Automated Triggers 를 설정한다.  
<img width="883" alt="스크린샷 2019-03-11 오후 3 17 41" src="https://user-images.githubusercontent.com/3138379/54106546-e518f500-4419-11e9-87d9-fcea0231a852.png">

2) add-stage 를 선택하여 Deploy-dev 를 생성한다.  
v2로 만들었기때문에 Deploy(manifest) 방식으로 설정을 하고  
Deployment 를 생성하는 yaml 파일을 적용하였다.  

<img width="1218" alt="스크린샷 2019-03-11 오후 3 21 29" src="https://user-images.githubusercontent.com/3138379/54106545-e518f500-4419-11e9-8369-f86ab9c76edf.png">