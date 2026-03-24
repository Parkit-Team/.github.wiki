
## 1. 개요
Unit 3는 사용자에게 코칭 정보를 시각화하여 제공하고, 서비스 전체의 상태를 모니터링합니다.

## 2. 프론트엔드 (React)
- **기술 스택:** React, SockJS, STOMP Client
- **UI 컴포넌트:**
  - `SteeringCounter`: 핸들 각도 및 회전수 시각화
  - `SensorData`: 전후좌우 장애물 거리 바 차트
  - `CoachingPoint`: 상태별 맞춤 문구 및 TTS 지원
  - `ScoreBoard`: 실시간 주차 점수 산정

## 3. 점수 시스템 (Scoring)
사용자의 주차 정확도에 따라 실시간으로 점수를 가감합니다 (기본 70점에서 시작).
- **위험 (Danger):** 0.5초당 -1점
- **양호 (Success):** 0.5초당 +1점
- **경고 (Warning):** 점수 변동 없음

## 4. 통합 관제 (Monitoring)
Prometheus와 Grafana를 활용하여 시스템 전반의 메트릭을 수집합니다.
- **수집 항목:**
  - Socket.io 연결 클라이언트 수
  - Kafka 토픽별 지연율 (Lag)
  - K8s Pod 리소스 사용량
- **접근 방법:** `kubectl port-forward`를 통해 로컬에서 대시보드 확인 가능.

---

## 상세 작업일지 (Unit 3: UI & Monitoring)
각 주차별 상세 개발 내역은 아래 문서에서 확인하실 수 있습니다.
- [**1주차: 기술 스택 및 프로토타입 (React, Figma, Prometheus)**](Unit3/Week1.md)
- [**2주차: UI 컴포넌트 및 소켓 연동 (Steering, Sensor, STOMP)**](Unit3/Week2.md)
- [**3주차: 점수 시스템 및 관제 고도화 (Score, TTS, Dashboards)**](Unit3/Week3.md)

---
- 상위 문서: [Home](Home.md)
