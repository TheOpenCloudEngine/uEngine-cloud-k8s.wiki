## dockerhub 에서 github 계정 trigger 연결
현재 프로젝트는 아래와 같은 구조로 되어있다.

```tree
TheOpenCloudEngine/uEngine-cloud-k8s
   .. 서브 프로젝트
   service-UI
   service-api
   .. 기타파일
```
그중 docker 로 build 를 하기 위한 DockerFile 은 각 서브 프로젝트 안에 위치하여있다.  

https://hub.docker.com/ 에 가입을 하고, 최초 docker 파일을 build, push 를 하였다면,  
아래와 같이 프로젝트가 생겨난다.  
<img width="963" alt="스크린샷 2019-03-28 오전 9 47 46" src="https://user-images.githubusercontent.com/3138379/55121599-94560b80-513e-11e9-9e11-35e4a0d69701.png">


우리의 목표는 github 에 코드가 커밋되었을때, 자동으로 docker 이미지가 생성되도록 하는게 목적이고,  
최종적으로 클라우드에 docker 이미지가 배포가 되어 운영되도록 하는 것이 목적이다.  
여러가지 프로젝트중 service-api 프로젝트를 기준으로 설명한다.  

### 1. 도커 허브 에서 깃헙 계정 연결
우선 도커허브의 오른쪽 상단의 Account Setting 항목을 클릭한다.  
아래 이미지와 같이 github 링크연결을 클릭하고, access 를 클릭하여 주면 된다.  
![](https://docs.docker.com/docker-hub/builds/images/linking-connect-providers.png)

자세한 설명은 https://docs.docker.com/docker-hub/builds/link-source/ 에서 확인가능하다.  


### 2. 도커허브 빌드 설정

<img width="1010" alt="스크린샷 2019-03-28 오전 10 01 40" src="https://user-images.githubusercontent.com/3138379/55122017-8acda300-5140-11e9-838c-c7c9556b416c.png">

SOURCE REPOSITORY 에 빌드하려는 타겟 프로젝트를 설정하고,  
아래 하단에 Build Context 에 서브 프로젝트를 설정하여서, 해당 프로젝트를 선택하도록 하였다.  

이제 save and build 버튼을 클릭하여, 정상적으로 빌드가 되는지 확인을 해보면 된다.  

