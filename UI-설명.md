# 1. 화면 기능 설명
### 1. 현재 서비스중인 Pod, Deployment, Service 들의 정보를 조회하여 테이블로 보여준다. (Namespace별 혹은 전체)
### 2. 새로운 Pod, Deployment, Service를 배포하거나, 기존에 배포되어 있는 것을 수정, 또는 삭제 할 수 있다.


# 2. 화면 설명
![UI 전체구조](https://user-images.githubusercontent.com/16382067/54516154-7a2f6700-49a1-11e9-8cc7-e3a8f95bad83.png)
###### 최초 로드시 화면
### 각 버튼의 정보는 다음과 같다.
## 1. Namespace 선택 메뉴
보고싶은 Namespace를 선택하여 확인 할 수 있다. (전체 조회 또는 Namespace별 조회)
###### 현재 Pod, Deployment, Service 중 1개라도 존재하는 Namespace만 목록에 있음.

## 2. Pod, Deployment, Service 선택 메뉴
위에서 선택한 Namespace를 기준으로 Pod, Deployment, Service 중 1가지를 선택하여 확인 할 수 있다.

## 3. 결과 테이블
위에서 선택한 Namespace와 타입을 기준으로 결과를 조회하여 표시한다.

![podresult](https://user-images.githubusercontent.com/16382067/54518256-30e21600-49a7-11e9-8ce3-682a07f38693.png)
###### Namespace Default를 기준으로 Pod를 조회한 화면
##### 아래의 Kubernetes 명령어와 같다.
```console
# pod 조회
example@ex~$ kubectl get po
NAME                                       READY   STATUS    RESTARTS   AGE
deploy-monitor-676768f57b-vksn2            2/2     Running   0          4d
pod-monitor-576ddd78b-xf7rm                2/2     Running   0          6d
service-kube-controller-5f68c6b48d-vgp9n   2/2     Running   0          4d
service-monitor-6bc8dd946-pn2g7            2/2     Running   0          6d
serviceapi-bb7d6458b-nmznt                 2/2     Running   0          4d
serviceui-679b6b749f-lpjl4                 2/2     Running   0          10d
```

![deployresult](https://user-images.githubusercontent.com/16382067/54518192-1445de00-49a7-11e9-941d-ec7d80fd584a.png)
###### Namespace Default를 기준으로 Deployment를 조회한 화면
##### 아래의 Kubernetes 명령어와 같다.
```console
# deployment 조회
example@ex~$ kubectl get deploy
NAME                      DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
deploy-monitor            1         1         1            1           6d
pod-monitor               1         1         1            1           6d
service-kube-controller   1         1         1            1           6d
service-monitor           1         1         1            1           6d
serviceapi                1         1         1            1           6d
serviceui                 1         1         1            1           10d
```
![svcresult](https://user-images.githubusercontent.com/16382067/54518179-0db76680-49a7-11e9-8622-b98c5feed2db.png)
###### Namespace Default를 기준으로 Service를 조회한 화면
##### 아래의 Kubernetes 명령어와 같다.
```console
# service 조회
example@ex~$ kubectl get svc
NAME         TYPE           CLUSTER-IP       EXTERNAL-IP            PORT(S)          AGE
kubernetes   ClusterIP      CLUSTER-IP       <none>                 443/TCP          26d
serviceapi   ClusterIP      CLUSTER-IP       <none>                 8080/TCP         6d
serviceui    LoadBalancer   LoadBalancer     <none>                 8080:30856/TCP   10d
```

## 4. ADD 버튼
ADD 버튼은 선택한 Namespace와, Type을 기준으로 YAML을 작성하여 배포한다.

![image](https://user-images.githubusercontent.com/16382067/54518256-30e21600-49a7-11e9-8ce3-682a07f38693.png)
###### 최초화면

### 1. 사용법
1. 작성되어있는 YAML파일(현재 ---로 여러개로 나뉘어져 있는 YAML 파일은 불가) 을 불러오거나 또는 Template을 선택하여 기본 형태를 로드한다.   
1. YAML을 작성 후, Confirm 버튼을 누르면 배포된다.

### 2. 예제
#### nginx pod를 default namespace에 배포하는 방법.
1. namespace default 설정, pod를 조회한 화면에서 Add버튼을 클릭하고 Template를 누르면 기본 pod yaml의 형태가 나온다.
![image](https://user-images.githubusercontent.com/16382067/54518898-ac909280-49a8-11e9-92f0-26bb2a6841d0.png)

2. 작성은 왼쪽 CodeEditor와, 오른쪽의 Input 에서 모두 작성가능하다.
![image](https://user-images.githubusercontent.com/16382067/54519024-fb3e2c80-49a8-11e9-95b7-6fbd042c408e.png)
오른쪽의 Input창에 podname과, pod image에 nginx 를 입력 후 confirm을 누른다.

3. 배포가 된 것을 확인 할 수 있다.
![image](https://user-images.githubusercontent.com/16382067/54519193-4fe1a780-49a9-11e9-82a6-16ab90cb39a4.png)
```console
# pod 조회
example@ex~$ kubectl get po -w
NAME                                       READY   STATUS    RESTARTS   AGE
deploy-monitor-676768f57b-vksn2            2/2     Running   0          4d2h
pod-monitor-576ddd78b-xf7rm                2/2     Running   0          6d2h
service-kube-controller-5f68c6b48d-vgp9n   2/2     Running   0          4d2h
service-monitor-6bc8dd946-pn2g7            2/2     Running   0          6d2h
serviceapi-bb7d6458b-nmznt                 2/2     Running   0          4d2h
serviceui-679b6b749f-lpjl4                 2/2     Running   0          10d
nginx   0/2   Pending   0     0s
nginx   0/2   Pending   0     0s
nginx   0/2   Init:0/1   0     0s
nginx   0/2   PodInitializing   0     2s
nginx   2/2   Running   0     10s
```
###### 아래의 Kubernetes 명령어와 같다.
```console
# pod 등록
example@ex~$ kubectl apply -f example.yaml
```

## 5. Edit, Delete 버튼
