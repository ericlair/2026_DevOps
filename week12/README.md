# 12주차: GitHub Actions CI

## 1. CI 구성
- build.yml: 코드 검사(ruff), 테스트(unittest), 이미지 빌드 순서로 실행
- 이미지 푸시는 main 브랜치에서만 하고, 태그는 커밋 해시 7자리

## 2. 브랜치, PR, 머지
feature/ci-setup 브랜치에서 작업하고 PR #3을 만들어 CI 통과를 확인한 뒤 squash 머지했다.

## 3. Actions 실행 결과
    completed	success	ci: add build workflow and tests, title new (#3)	Build and Push Image	main	push	46367806763	1m23s	2026-11-30T06:48:08Z
    completed	success	ci: add build workflow and tests, title new	Build and Push Image	feature/ci-setup	pull_request	46367605126	56s	2026-11-30T06:37:03Z

![Actions](images/01-actions.png)

![Packages](images/02-package.png)

## 4. 클러스터에 새 이미지 적용
    NAME        READY   UP-TO-DATE   AVAILABLE   AGE     CONTAINERS   IMAGES                               SELECTOR
    guestbook   2/2     2            2           6d14h   web          ghcr.io/ericlair/guestbook:3b83d43   app=guestbook

![제목 new](images/03-new.png)

## 5. main 브랜치 보호 규칙
규칙 종류:

    pull_request
    required_status_checks

## 6. 막혔던 것
- main CI의 이미지 푸시가 denied: permission_denied: write_package 로 실패했다. 패키지를 내 PC에서 먼저 올려 저장소와 연결이 안 된 것이 원인으로 추정한다. 패키지 설정에서 저장소에 Write 권한을 주고 실패한 실행만 재실행하니 성공했다.
- 컴퓨터 재시작 후 파드가 0/1로 남았다. 앱이 DNS가 뜨기 전에 시작해 redis를 못 찾고 메모리 모드로 굳어서였다. set image로 파드를 새로 만들어 해결했다.
