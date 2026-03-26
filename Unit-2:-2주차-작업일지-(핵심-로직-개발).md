## 03.03 (화) ~ 03.04 (수)
- **Kafka Consumer 구현:** 
  - `@KafkaListener`를 이용해 `sensor-topic` 데이터를 DTO로 파싱 및 처리.
- **위험 감지 알고리즘:** 
  - 물리 위도/경도가 아닌 센서 거리값(Distance, cm) 기반의 코칭 엔진 개발.
  - 전후방 200cm, 좌우 80cm 임계값 로직 적용.
- **주차 상태 제어 (State Control):** 
  - 4개 시나리오 단계(진입-조향-후향조향-정렬)에 따른 동적 상태 전이 로직 완성.
  - 하드웨어 제약을 고려한 핸들 회전 임계값(500도) 및 오차 허용(2도) 반영.

## 03.05 (목)  03.06 (금)
- **비즈니스 로직 테스트 (Kotest):** 
  - `BehaviorSpec`을 활용하여 가상 센서값 입력 시 정확한 `coachingId`가 반환되는지 단위 테스트 수행.
- Kafka Consumer 구현

## 3.6 금
- Kafka pub/sub 로컬 테스트 완료
- **Jenkins CI/CD 연동:** 
  - Dockerfile 작성 및 Jenkins 파이프라인을 통한 자동 빌드/배포 환경 구축.