# Week 10 - 쿠버네티스 배포와 서비스

## 1. Deployment와 Service 배포

    kubectl apply -f k8s/deployment.yaml
    kubectl apply -f k8s/service.yaml

image는 `ghcr.io/ericlair/guestbook:v1`, replicas는 2로 시작했다. Service는 NodePort 30080이다.

## 2. scale 5

`kubectl scale deployment guestbook --replicas=5` 후 Pod 5개가 모두 1/1 Running이 되었다.

![scale 5](images/01-scale5.png)

## 3. Service 로드밸런싱

`minikube service guestbook` 주소에서 새로고침할 때마다 Pod/Host 이름이 바뀌었다.

![Pod/Host 1](images/02-lb-1.png)
![Pod/Host 2](images/02-lb-2.png)
![Pod/Host 3](images/02-lb-3.png)

## 4. Pod 삭제 후 복구

Pod 하나를 지우자 Terminating이 되고, 새 Pod가 Pending에서 Running이 되어 5개가 유지되었다.

![복구](images/03-recover.png)

## 5. 롤링 업데이트 (v1 -> v2)

    kubectl set image deployment/guestbook web=ghcr.io/ericlair/guestbook:v2
    deployment.apps/guestbook image updated

    kubectl rollout status deployment/guestbook
    deployment "guestbook" successfully rolled out

    kubectl rollout history deployment/guestbook
    REVISION  CHANGE-CAUSE
    1         <none>
    2         <none>

v2에서는 빈 방명록 문구가 "첫 글의 주인공이 되어주세요!"로 바뀌었고 Pod 이름의 해시도 바뀌었다. v1은 "아직 방명록이 비어 있습니다."였다.

![v2](images/04-v2.png)

## 6. 롤백

    kubectl rollout undo deployment/guestbook
    deployment.apps/guestbook rolled back

    kubectl rollout status deployment/guestbook
    deployment "guestbook" successfully rolled out

    kubectl get rs
    NAME                   DESIRED   CURRENT   READY
    guestbook-58d6bbd88    5         5         5
    guestbook-8495f8dcb5   0         0         0

    kubectl rollout history deployment/guestbook
    REVISION  CHANGE-CAUSE
    2         <none>
    3         <none>

IMAGES가 `ghcr.io/ericlair/guestbook:v1`로 돌아왔다.

![롤백](images/05-rollback.png)

## 7. 이해한 내용

- ReplicaSet은 Deployment가 버전마다 만드는 관리자이고, 이름 끝의 해시가 버전을 구분한다.
- Service는 계속 바뀌는 Pod 앞에 고정된 입구를 만들어 요청을 Pod들에 나눠 준다. 그래서 새로고침하면 Pod/Host가 바뀐다.
- 롤링 업데이트는 새 버전 Pod를 늘리고 옛 버전 Pod를 줄이면서 교체해서 서비스가 끊기지 않는다.
- 롤백은 옛 ReplicaSet을 다시 켜는 것이다. 이미지 같은 Pod 템플릿만 되돌리고 replicas는 현재 값(5)을 유지한다.
- 롤백하면 옛 버전이 새 REVISION 번호로 기록되어 history가 1, 2에서 2, 3이 되었다.
