# DevOps 기말 프로젝트

## 프로젝트 소개
- 이름: 유강현 방명록
- 애플리케이션: Flask 기반 방명록
- 저장소: Redis
- 실행 환경: Kubernetes (minikube)

## 사용 기술
- GitHub / GitHub Actions
- Docker / GHCR
- Kubernetes / Argo CD
- ConfigMap / Secret / Redis
- Prometheus / Grafana

## CI/CD 구현
1. GitHub에 코드 변경 및 PR 병합
2. GitHub Actions에서 Python 문법 검사
3. Docker 이미지 빌드 및 GHCR 업로드
4. Deployment의 이미지 태그 변경 후 GitHub 반영
5. Argo CD가 변경 사항을 감지하고 Kubernetes 자동 배포

## 실습 및 검증
- Deployment replicas 2개 실행
- Pod 자동 복구 및 롤링 업데이트 확인
- Argo CD Self-Heal 및 Prune 확인
- Redis 연동 및 ConfigMap 제목·색상 변경
- Metrics Server 및 Grafana 모니터링
- 부하 테스트 및 로그 확인

## 오류 해결 사례

### ImagePullBackOff 오류
- 증상: GitHub Actions 빌드는 성공했지만 Kubernetes에서 새 Pod 실행 실패
- 원인: Docker 이미지가 AMD64만 지원하여 ARM64 기반 minikube에서 실행 불가
- 해결: GitHub Actions에 QEMU와 Buildx를 추가하여 AMD64·ARM64 이미지 동시 빌드
- 결과: 새 Pod 2개 Running, Argo CD Synced / Healthy

## 결과
- GitHub Actions 빌드 성공
- Argo CD Synced / Healthy
- Guestbook Pod 2개 Running
- Redis 연결 성공
- 방명록 웹페이지 정상 실행
