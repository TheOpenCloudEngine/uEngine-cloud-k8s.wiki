```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dowork-deploy
  labels:
    app: dowork-deploy
spec:
  selector:
    matchLabels:
      app: dowork-deploy
  template:
    metadata:
      labels:
        app: dowork-deploy
    spec:
      containers:
      - name: dowork-pod
        image: sanaloveyou/jobconsume:v1
```


kubectl apply -f dowork-deploy.yaml
로 deploy 생성