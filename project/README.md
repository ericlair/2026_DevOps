# DevOps 프로젝트 완주 기록

- 작성자: 202444015 유지현
- 저장소: https://github.com/ericlair/2026_DevOps

## 한 줄 요약
방명록(guestbook) 앱을 Docker, 쿠버네티스, GitHub Actions CI, Argo CD(GitOps)로 이어서 Git 기준으로 자동 배포되게 만들었다.

## 주차별 기록
- 9주차: 쿠버네티스 기초, minikube에 방명록 배포 ([week09](../week09/README.md))
- 10주차: 스케일링, 롤링 업데이트, 롤백 ([week10](../week10/README.md))
- 11주차: ConfigMap, Secret, readiness와 liveness 프로브 ([week11](../week11/README.md))
- 12주차: GitHub Actions CI, 이미지 자동 저장(ghcr.io), main 보호 규칙 ([week12](../week12/README.md))
- 13주차: Argo CD GitOps, selfHeal, prune, git revert 롤백, CI에서 배포까지 ([week13](../week13/README.md))

## 최종 흐름
코드 수정 후 PR, GitHub Actions의 검사와 테스트, main 머지, 이미지 빌드와 ghcr.io 저장(태그는 커밋 해시 7자리), 이미지 태그를 PR로 수정, Argo CD가 감지해 클러스터에 반영.

## 막혔던 것
- 10주차: 파드가 1/2 Error. create와 apply를 섞어 컨테이너가 합쳐진 것이 원인. Deployment를 삭제하고 apply로 다시 만들어 해결.
- 11주차: ImagePullBackOff. 교안의 이미지를 찾을 수 없어서 내 이미지(ghcr.io/ericlair/guestbook:v1)로 바꿔 해결.
- 12주차: main CI의 이미지 푸시가 permission_denied: write_package로 거부됨. 내 PC에서 먼저 올린 패키지가 저장소와 연결되지 않은 것으로 추정. 패키지 설정에서 저장소에 Write 권한을 주고 실패한 실행을 재실행해 해결.
- 12주차: 컴퓨터 재시작 후 파드가 0/1. DNS가 뜨기 전에 앱이 시작해 redis를 못 찾은 것으로 보임. 파드를 새로 만들어 해결.

## 발표 자료
docs/presentation.html (사진은 docs/images)

## 배운 점
- Git을 기준으로 두면 기록과 롤백이 쉽다.
- 자동 검사와 보호 규칙이 있으면 main이 깨지지 않는다.
- 에러는 로그와 Events의 문구에서 원인을 찾을 수 있다.
