# Week 09 - 쿠버네티스 첫 배포

## 1. 사용한 도구와 kubectl get nodes

사용한 도구: minikube (driver: docker)

```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   28d   v1.37.0
```

![노드 상태](images/01-nodes.png)

## 2. Pod를 지운 뒤 새 Pod가 생성되는 화면

`kubectl create deployment mynginx --image=nginx --replicas=3`으로 Pod 3개를 만든 뒤, 한 터미널에서 Pod 하나를 지우고 다른 터미널의 `kubectl get pods -w`로 관찰했다. 지운 Pod는 Terminating이 되고 새 Pod가 Pending에서 Running이 되었다.

![자가 치유](images/02-selfheal.png)

## 3. 쿠버네티스에서 띄운 방명록

`kubectl create deployment guestbook --image=ghcr.io/ericlair/guestbook:v1` 후 `kubectl port-forward deployment/guestbook 8080:5000`으로 접속했다. 화면 배지에 Pod/Host가 보인다.

![방명록 화면](images/03-guestbook.png)
