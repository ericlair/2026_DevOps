# Week 11 - 쿠버네티스 설정과 상태 점검

ConfigMap/Secret으로 설정을 이미지에서 분리하고, Redis를 쿠버네티스에 배포하고, liveness/readiness 프로브를 붙였다.

## 1. Secret을 base64 -d로 읽은 화면

    kubectl get secret guestbook-secret -o yaml
    kubectl get secret guestbook-secret -o jsonpath='{.data.REDIS_PASSWORD}' | base64 -d; echo

![secret base64 -d](images/01-secret.png)

### 왜 안전하지 않은가
- Secret의 값은 암호화가 아니라 base64로 글자를 바꿔 적은 것(인코딩)일 뿐이라, `base64 -d` 한 줄이면 원래 값이 나온다.
- 인코딩은 되돌릴 수 있는 변환, 암호화는 키가 있어야 풀리는 변환, 해시는 되돌릴 수 없는 변환이다.
- `stringData`로 쓴 `secret.yaml`에는 평문이 그대로 있어서 Git에 올리면 노출된다. 그래서 `secret.yaml`은 `.gitignore`로 제외하고 `CHANGE_ME`로 바꾼 `secret.yaml.example`만 올렸다.
- 실제 서비스에서는 접근 권한 관리, 저장 시 암호화, 외부 비밀 관리 도구를 함께 쓴다.

## 2. ConfigMap만 바꿔서 제목/색이 바뀐 화면

이미지를 다시 빌드하거나 코드를 고치지 않고 ConfigMap만 수정했다.

    kubectl patch configmap guestbook-config --type merge -p '{"data":{"APP_TITLE":"에릭 방명록","THEME_COLOR":"#546e7a"}}'
    kubectl rollout restart deployment guestbook
    kubectl rollout status deployment guestbook

| | 변경 전 | 변경 후 |
|---|---|---|
| APP_TITLE | 방명록 (k8s) | 에릭 방명록 |
| THEME_COLOR | #16a34a | #546e7a |

![변경 후](images/02-after.png)

- 환경 변수는 프로세스가 시작할 때 정해지므로, ConfigMap을 고쳐도 떠 있는 Pod는 모른다. 그래서 `rollout restart`로 Pod를 새로 띄웠다.
- 방명록 글은 Redis에 있어서 사라지지 않는다.

## 3. 프로브 실패 캡처

### readiness 실패 (READY 0/1)
Redis를 0개로 줄이면 `/readyz`가 실패해서, guestbook Pod는 Running이지만 READY가 0/1이 된다. 재시작되지는 않고 Service 대상에서만 빠진다.

    kubectl scale deployment redis --replicas=0
    kubectl get pods -w

![readiness 실패](images/03-readiness.png)

복구: `kubectl scale deployment redis --replicas=1` 후 READY 1/1 확인.

### liveness 실패 (RESTARTS 증가)
일부러 없는 경로(`/devops`)로 liveness를 설정했다. 검사가 404로 실패하자 쿠버네티스가 컨테이너를 재시작했고 RESTARTS가 계속 늘었다.

    kubectl patch deployment guestbook -p '{"spec":{"template":{"spec":{"containers":[{"name":"web","livenessProbe":{"httpGet":{"path":"/devops","port":5000},"periodSeconds":5,"failureThreshold":2}}]}}}}'
    kubectl get pods -w
    kubectl describe pod <이름>

![RESTARTS 증가](images/04-restarts.png)

![Events의 Liveness probe failed](images/05-events.png)

원복: `kubectl apply -f k8s/deployment.yaml`

readiness는 Pod를 트래픽에서만 빼고, liveness는 Pod를 재시작시킨다는 차이를 확인했다.

## 4. 트러블슈팅 3단 루틴

1. `kubectl get pods` - STATUS, READY, RESTARTS로 지금 상태를 본다.
2. `kubectl describe pod <이름>` - 맨 아래 Events에서 왜 그런지 단서를 찾는다.
3. `kubectl logs <이름>` (재시작을 반복하면 `--previous`) - 앱이 직접 남긴 에러를 본다.

## 5. 막혔던 것

교안의 deployment.yaml에 적힌 이미지 `ghcr.io/makyraen/inhatc-devops-guestbook:v1`를 적용했더니 새 Pod가 ImagePullBackOff가 되어 `rollout status`가 끝나지 않았다. `kubectl describe pod`와 `docker pull`로 확인하니 ghcr에서 그 이미지의 파일(manifest)을 찾을 수 없다는 `not found`가 나왔다. 내 설정 문제가 아니라 이미지 쪽 문제였다. 그래서 image를 내 이미지 `ghcr.io/ericlair/guestbook:v1`로 바꿔 다시 apply했고, `/healthz`와 `/readyz`가 모두 200으로 응답해서 롤아웃이 성공했다. 롤링 업데이트라서 새 Pod가 준비되지 않는 동안에도 옛 Pod 2개가 서비스를 유지했다.
