## 카프카 설치
1. helm 선정  
https://github.com/helm/charts/tree/master/incubator/kafka

선정이유 : 가장 많은 star 수와, 관련된 자료가 많음.  
         confluent 에서 kafka 관련한 솔루션과 ksql 를 개발하는등 많은 활동을 하고있음.  

2. 기본설치
```
kubectl create ns kafka
helm repo add incubator http://storage.googleapis.com/kubernetes-charts-incubator
helm install --name my-kafka --namespace kafka incubator/kafka
```

3. 제거
```
# --purge 옵션으로 관련된 모든 정보를 지운다. 
helm delete my-kafka --purge
```

4. 버전확인
```
kubectl -n kafka exec my-kafka-0 -- /usr/bin/kafka-topics --version

>> 2.0.1-cp1 (Commit:815feb8a888d39d9)
```