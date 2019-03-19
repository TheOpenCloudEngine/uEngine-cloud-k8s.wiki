# 1. 화면 기능 설명
##### 1. 현재 서비스중인 Pod, Deployment, Service 들의 정보를 조회하여 테이블로 보여준다. (Namespace별 혹은 전체)
##### 2. 새로운 Pod, Deployment, Service를 배포하거나, 기존에 배포되어 있는 것을 수정, 또는 삭제 할 수 있다.

# 2. 화면 각 메뉴 설명
![UI 전체구조](https://user-images.githubusercontent.com/16382067/54516154-7a2f6700-49a1-11e9-8cc7-e3a8f95bad83.png)
###### 최초 로드시 화면
### 각 버튼의 정보는 다음과 같다.
## 1. Namespace 선택 메뉴
#### 보고싶은 Namespace를 선택하여 확인 할 수 있다. (전체 조회 또는 Namespace별 조회)
###### 현재 Pod, Deployment, Service 중 1개라도 존재하는 Namespace만 목록에 있음.

## 2. Pod, Deployment, Service 선택 메뉴
#### 위에서 선택한 Namespace를 기준으로 Pod, Deployment, Service 중 1가지를 선택하여 확인 할 수 있다.

## 3. 결과 테이블
#### 위에서 선택한 Namespace와 타입을 기준으로 결과를 조회하여 표시한다.

## 4. ADD 버튼
#### ADD 버튼은 선택한 Namespace와, Type을 기준으로 YAML을 작성하여 배포한다.

## 5. Edit, Delete 버튼
#### 기존에 배포된 Pod, Deployment, Service를 수정 또는 삭제를 할 수 있다.

# 3. 메뉴 사용법

### [[ 1. 주요 사용방법 - 조회 | 1. 주요 사용방법 _ 조회 ]]
### [[ 2. 주요 사용방법 - 추가 | 2. 주요 사용방법 _ 추가 ]]
### [[ 3. 주요 사용방법 - 수정 | 3. 주요 사용방법 _ 수정 ]]
### [[ 4. 주요 사용방법 - 삭제 | 4. 주요 사용방법 _ 삭제 ]]