# 시스템 아키텍처 및 기술 스택

## 1. 아키텍처 다이어그램
전체 시스템은 **데이터 수집 -> 실시간 분석 -> 사용자 시각화**의 3단계 파이프라인으로 구성됩니다.

`Webots (Simulator) -> Sensor Bridge (Python) -> Kafka -> Spring Boot (Analysis) -> WebSocket (STOMP) -> React (UI)`

## 2. 기술 스택
- **데이터 파이프라인:** Python (Kafka Producer), Apache Kafka (KRaft Mode)
- **백엔드:** Java 17, Spring Boot 3, Spring Kafka, Spring WebSocket (STOMP), Redis, PostgreSQL
- **프론트엔드:** React, Tailwind CSS, SockJS
- **인프라:** Kubernetes (k3s), ArgoCD, Ingress NGINX
- **모니터링:** Prometheus, Grafana

## 3. 팀 구조 및 역할
| 유닛 | 담당 인원 | 주요 역할 |
|:---:|:---:|:---|
| **Unit 1** | 이예은 / 김희라 | Kafka 클러스터 관리, Webots 센서 데이터 브릿지 개발 |
| **Unit 2** | 김리나 / 유진 | 실시간 위험 감지 알고리즘 및 WebSocket 서버 구축 |
| **Unit 3** | 이채운 / 배유하 | React 기반 코칭 UI 및 Prometheus 통합 대시보드 구축 |

---
- 상위 문서: [Home](Home.md)
