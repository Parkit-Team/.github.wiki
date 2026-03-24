## 02.26 (목)
- **프로젝트 초기화:** 
  - Kotlin 1.9, Java 17, Spring Boot 3.2.x 기반 프로젝트 생성.
  - Gradle 멀티 모듈 구조 고민 (최종적으로 단일 모듈로 빠른 프로토타이핑 결정).
- **데이터베이스 연동:** 
  - PostgreSQL 및 Redis 연동 설정.
  - Redis를 이용한 실시간 세션 관리 설계.

## 02.27 (금)
- **WebSocket 프로토콜 설계:** 
  - SockJS 및 STOMP를 이용한 양방향 통신 계층 구현.
  - `/topic/coaching` 채널을 통한 실시간 가이드 전송 구조 확립.
- **STOMP DTO 정의:** 
  - `CoachingData` 클래스 설계 (step, steer, distance 등).

---
- 상위 문서: [Unit 2: 실시간 분석 & 데이터 가이드](../Unit2_Analysis.md)
