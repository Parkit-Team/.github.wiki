# Unit 1: 3주차 작업일지 (고도화 및 GitOps)

## 03.09 (월) ~ 03.11 (수)
- **Kafka 클러스터 고도화:** 
  - Broker를 1개에서 3개로 확장하여 고가용성 구성.
  - `advertised.listeners` 설정을 통한 외부 통신 경로 최적화.
- **ArgoCD 배포 자동화:** 
  - ArgoCD 설치 및 GitHub 저장소 연동.
  - `app-of-apps` 패턴을 적용하여 인프라 및 앱 매니페스트 통합 관리.
- **Ingress NGINX 설정:** 
  - 외부에서 서비스 접속을 위한 Ingress Controller 설치 및 라우팅 규칙 정의.
- **최종 통합 테스트:** 
  - 전체 파이프라인(Webots -> Bridge -> Kafka -> Spring -> React) E2E 테스트 지원.