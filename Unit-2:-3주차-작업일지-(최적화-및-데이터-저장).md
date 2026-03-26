## 03.09 (월)
- Jenkins 활용 CI 파이프라인 구축 및 도커 환경 구성

## 03.10 (화)
- Jenkinsfile pipeline 테스트


## 03.11 (수)
* 기능 구현 준비 및 로직 설계:
    * Kafka 기반 데이터 흐름 및 코칭 로직 구조 설계
    * 서비스 간 데이터 전달 구조 정의
* 초기 구현 및 준비 작업:
    * 주요 기능 개발을 위한 서비스 구조 및 Kafka 연동 준비 (대규모 PR 이전 단계)
    * mock 기반 테스트 환경 구성 진행
* 실시간 파이프라인 구축 (Kafka → WebSocket):
    * analysis-service에서 Kafka sensor-topic을 consume하여 코칭 데이터 계산 후 coaching-event 발행 (#10)
    * socket-service에서 Kafka 메시지를 WebSocket(/topic/coaching)으로 브로드캐스트 (#10)
    * mock WebSocket endpoint 및 테스트용 데이터 스트림 구성 (#10)

## 03.12 (목)
* 데이터 영속화 (MongoDB):
    * 주차 세션 및 센서 로그를 MongoDB에 저장하는 구조 구현 (#15)
    * Kafka sensor-topic을 consume하여 RUNNING 세션에 센서 데이터 기록 (#21)
    * 첫 센서 데이터는 중복 없이 저장되도록 원자적 업데이트 적용 (#21)
* 환경 설정 및 트러블슈팅:
    * MongoDB URI를 환경변수 기반으로 통일하여 Kubernetes 연결 문제 해결 (#20)
    * Spring Mongo 설정 키 변경 대응 (spring.data.mongodb → spring.mongodb) (#27)
    * Redis 및 MongoDB 설정을 Kubernetes 환경에 맞게 수정 (#22, #24)
* 데이터 흐름 안정화:
    * mock 데이터와 실제 Kafka 데이터 분리 및 mock 기본 비활성화 (#19)
    * 코칭 로직 규칙 및 데이터 타입 정리 (#18)
* API 및 접근성 개선:
    * CORS 설정 추가로 프론트엔드 직접 호출 가능하도록 수정 (#23)

## 03.13 (금)
* 통합 테스트 및 검증:
    * Kafka → Socket → WebSocket → 프론트까지 End-to-End 흐름 검증
    * MongoDB 및 Redis 설정 반영 상태 점검
    * 실제 데이터 기반 동작 확인 (mock 제거 이후)