## 03.03 (화) ~ 03.04 (수)
- **Webots 시뮬레이션 환경 구축:** 
  - 주차장 맵 세팅 및 장애물(Wall) 배치.
  - 차량(Vehicle) 모델 로드 및 기본 주행 테스트.
- **Python Kafka Bridge 개발:** 
  - Webots Internal Controller를 통해 센서값(GPS, Compass) 추출.
  - `kafka-python` 라이브러리를 사용해 실시간 Kafka Producer 구현.
- **데이터 스키마 정의:** 
  - `sensor_id`, `distance`, `timestamp`를 포함한 JSON 포맷 확정.

## 03.05 (목) ~ 03.06 (금)
- **성능 튜닝:** 
  - Kafka Pod의 Heap Size(`-Xmx1G`) 조정으로 Out of Memory 방지.
- **데이터 흐름 검증:** 
  - Webots 구동 시 `sensor-raw` 토픽에 데이터가 100ms 간격으로 정상 적재되는지 확인.
  - Python Producer에서 `api_version=(3, 6, 1)` 명시를 통한 메타데이터 타임아웃 해결.

---
- 상위 문서: [Unit 1: 플랫폼 & 메시징 가이드](https://github.com/Parkit-Team/.github/wiki/Unit-1:-%ED%94%8C%EB%9E%AB%ED%8F%BC-&-%EB%A9%94%EC%8B%9C%EC%A7%95-%EA%B0%80%EC%9D%B4%EB%93%9C)
