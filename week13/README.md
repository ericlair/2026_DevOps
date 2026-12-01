# 13주차: GitOps (Argo CD)

## 1. Argo CD 설치와 앱 등록
argocd 네임스페이스에 Argo CD를 설치하고, 저장소 루트의 argocd-application.yaml로 guestbook 앱을 등록했다. 자동 동기화에서 prune과 selfHeal을 켰다. (PR #5)

    NAME        SYNC STATUS   HEALTH STATUS
    guestbook   Synced        Healthy

![Synced Healthy](images/01-synced.png)

## 2. Git으로 변경: replicas 2 에서 4
deployment.yaml의 replicas를 4로 바꾼 PR #6을 머지하자 Argo CD가 파드를 4개로 늘렸다.

![replicas 4](images/02-scale4.png)

## 3. 손으로 변경: selfHeal
kubectl scale로 replicas를 10으로 늘렸더니 파드가 10개 만들어졌다.

    NAME                         READY   STATUS              RESTARTS      AGE
    guestbook-86f549bd56-2zvnp   1/1     Running             0             3m48s
    guestbook-86f549bd56-8fp7s   1/1     Running             0             11m
    guestbook-86f549bd56-g92p2   0/1     ContainerCreating   0             0s
    guestbook-86f549bd56-gmhcq   1/1     Running             0             11m
    guestbook-86f549bd56-jdw4r   1/1     Running             0             3m48s
    guestbook-86f549bd56-m87nw   0/1     ContainerCreating   0             0s
    guestbook-86f549bd56-rrdvz   0/1     ContainerCreating   0             0s
    guestbook-86f549bd56-sz82t   0/1     ContainerCreating   0             0s
    guestbook-86f549bd56-v2qhv   0/1     ContainerCreating   0             0s
    guestbook-86f549bd56-vgxn4   0/1     ContainerCreating   0             0s

잠시 뒤 Argo CD가 Git 기준(4개)으로 되돌려 늘어난 파드 6개가 삭제되었다.

![selfHeal](images/03-selfheal.png)

## 4. 롤백: git revert
replicas 4 커밋을 git revert로 되돌리는 PR #7을 머지하자 4개에서 2개로 복구되었다.

    NAME        READY   UP-TO-DATE   AVAILABLE   AGE
    guestbook   4/4     4            4           6d15h
    guestbook   4/2     4            4           6d15h
    guestbook   2/2     2            2           6d15h

## 5. prune: Git에서 지우면 클러스터에서도 삭제
hello.yaml(ConfigMap)을 추가한 PR #8을 머지하자 클러스터에 생겼다.

    NAME    DATA   AGE
    hello   1      44s

hello.yaml을 git rm으로 지운 PR #9를 머지하자 클러스터에서도 사라졌다.

    Error from server (NotFound): configmaps "hello" not found

## 6. CI에서 배포까지
제목을 CI/CD로 바꾼 PR #10을 머지하자 CI가 이미지를 빌드했고(태그 8dc8817), 이 태그를 deployment.yaml에 넣은 PR #11을 머지하자 Argo CD가 새 이미지로 교체했다.

    NAME        READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES                               SELECTOR
    guestbook   2/2     2            2           6d15h   web          ghcr.io/ericlair/guestbook:8dc8817   app=guestbook

![CI/CD](images/04-cicd.png)
