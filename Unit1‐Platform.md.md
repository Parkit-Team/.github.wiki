# 🛰️ Unit 1: 플랫폼 & 메시징 가이드

## 1. 개요
Unit 1은 시뮬레이션 환경(Webots) 구축과 메시지 브로커(Kafka) 인프라를 담당합니다.

## 2. Webots 센서 브릿지 (Python)
Webots 시뮬레이터에서 추출한 센서 데이터를 Kafka로 전송하는 파이썬 프로듀서 설정입니다.

### Producer 예시 (kafka-python)
```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['10.100.100.82:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    api_version=(3, 6, 1)
)

# 데이터 전송 예시
producer.send('sensor-raw', value={"sensor_id": "front", "distance": 1.5})
producer.flush()
```

## 3. Kafka on Kubernetes (KRaft 모드)
ZooKeeper 없이 실행되는 최신 KRaft 모드 Kafka 설정 가이드입니다.

### 핵심 설정 (kafka-complete.yaml)
- **Service Type:** ClusterIP (고정 IP `10.100.100.82` 권장)
- **Image:** `public.ecr.aws/bitnami/kafka:3.6.1-debian-11-r0`
- **Heap Size:** `-Xmx1G -Xms1G` (메모리 2Gi 제한 기준)

### 주요 환경 변수
- `KAFKA_CFG_PROCESS_ROLES`: `controller,broker`
- `KAFKA_CFG_ADVERTISED_LISTENERS`: `PLAINTEXT://[고정IP]:9092`
- `ALLOW_PLAINTEXT_LISTENER`: `yes`

---

## 📅 상세 작업일지 (Unit 1: Platform & Messaging)
각 주차별 상세 개발 내역은 아래 문서에서 확인하실 수 있습니다.
- [**1주차: 인프라 기초 수립 (k3s, Kafka)**](Unit1/Week1.md)
- [**2주차: 시뮬레이션 및 데이터 브릿지 (Webots, Python)**](Unit1/Week2.md)
- [**3주차: 고도화 및 배포 자동화 (Broker 1->3, ArgoCD)**](Unit1/Week3.md)

---
- 상위 문서: [Home](Home.md)
