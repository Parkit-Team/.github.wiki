## 02.26 (목) ~ 02.27 (금)
- **k3s 클러스터 설치:** 
  - Ubuntu 22.04 LTS 서버에 가벼운 Kubernetes 배포판인 k3s 설치 완료.
  - 마스터 노드 및 에이전트 노드 연결 확인.
- **Kafka 인프라 선정:** 
  - 처음에는 Strimzi Operator를 고려했으나, 현재 클러스터 리소스 및 설정 편의성을 위해 Bitnami Helm Chart 기반 Kafka(3.6.1)로 선회.
  - KRaft 모드(ZooKeeper-less)를 사용하여 아키텍처 단순화.
- **네트워크 설정:** 
  - Kafka 수신 대기열을 위한 ClusterIP 및 외부 노출을 위한 Ingress 고민 (최종적으로 실내망 고정 IP 사용 결정).
- **토픽 생성:** 
  - `sensor-raw` 토픽 생성 (Partition: 3, Replication Factor: 1).
  - `kafka-console-producer`를 이용하여 문자열 데이터 송수신 테스트 성공.

---
- 상위 문서: [Unit 1: 플랫폼 & 메시징 가이드](https://github.com/Parkit-Team/.github/wiki/Unit-1:-%ED%94%8C%EB%9E%AB%ED%8F%BC-&-%EB%A9%94%EC%8B%9C%EC%A7%95-%EA%B0%80%EC%9D%B4%EB%93%9C)
