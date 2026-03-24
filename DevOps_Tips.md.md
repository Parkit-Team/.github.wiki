# DevOps 및 트러블슈팅

## 1. 인프라 설정
- **Kubernetes (k3s):** 경량화된 k3s 클러스터 위에 모든 서비스를 파드(Pod) 형태로 배포.
- **GitOps (ArgoCD):** GitHub 저장소의 원격 매니페스트와 실시간 동기화하여 배포 자동화.

## 2. 개발 효율화 팁
지루한 SSH 접속과 포워딩을 단축하기 위한 별칭(Alias) 설정입니다.

### SSH Alias 설정 (`~/.zshrc`)
```bash
# 단순 접속
alias sshp='ssh basic@192.168.201.98 -p 10003'

# 프로메테우스 포트포워딩 포함 접속
alias mon='ssh -L 9090:localhost:9090 basic@192.168.201.98 -p 10003'
```

## 3. 주요 트러블슈팅
### Kafka Cluster ID Mismatch
- **현상:** 카프카 파드가 무한 재시작되며 로그에 ID 불일치 에러 발생.
- **원인:** 볼륨에 저장된 구버전 ID와 YAML 설정값의 충돌.
- **해결:** 볼륨을 비우거나 로그에 찍힌 ID를 YAML의 `KAFKA_KRAFT_CLUSTER_ID`로 업데이트.

### Python Kafka Metadata Timeout
- **현상:** Producer 연결은 되나 데이터 전송 시 타임아웃 발생.
- **해결:** `KafkaProducer` 생성 시 `api_version=(3, 6, 1)`을 명시하여 버전 핸드쉐이크 과정을 강제 지정.

---
- 상위 문서: [Home](Home.md)
