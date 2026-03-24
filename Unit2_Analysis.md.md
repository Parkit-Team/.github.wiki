# Unit 2: 실시간 분석 & 데이터 가이드

## 1. 개요
Unit 2는 Kafka로부터 수집된 데이터를 가공하여 주차 코칭 로직을 실행하고, WebSocket을 통해 프론트엔드에 결과를 전달합니다.

## 2. 단계별 상태 제어 (State Control)
전체 주차 과정을 4개 단계로 분리하여 복잡한 물리 연산을 단순화했습니다.
- **Step 1 (진입/정지):** 특정 지점까지 직진 (속도가 0이 되면 완료)
- **Step 2 (조향):** 목표 각도까지 핸들 회전 (각도 일치 시 완료)
- **Step 3 (후진):** 핸들 고정 상태로 후진 (후방 센서 임계값 도달 시 완료)
- **Step 4 (정렬):** 핸들을 정중앙으로 풀고 세션 종료

## 3. 위험 감지 알고리즘 (Risk Detection)
실시간 거리 데이터를 바탕으로 코칭 ID를 결정하는 핵심 로직입니다.

### 임계값 설정
- **전/후방:** 200cm 이하 시 위험 (`coachingId: 1, 2`)
- **좌/우:** 80cm 이하 시 위험 (`coachingId: 3, 4`)

### 로직 예시 (Kotlin)
```kotlin
val coachingId = when {
    front < 200 -> 2 // 전방 위험
    back < 200 -> 1  // 후방 위험
    right < 80 -> 3  // 우측 위험
    left < 80 -> 4   // 좌측 위험
    else -> 5        // 양호 (정상 진행)
}
```

## 4. 기술적 차별점
- **Kotest 도입:** Kafka 인프라 없이도 순수 비즈니스 로직을 검증할 수 있도록 `BehaviorSpec` 기반의 단위 테스트 환경 구축.
- **비동기 처리:** 분석 결과를 PostgreSQL에 저장할 때 메인 파이프라인 지연을 방지하기 위해 비동기 저장 로직 적용.

---

## 상세 작업일지 (Unit 2: Analysis & Data)
각 주차별 상세 개발 내역은 아래 문서에서 확인하실 수 있습니다.
- [**1주차: 백엔드 아키텍처 설계 (Spring Boot, WebSocket)**](Unit2/Week1.md)
- [**2주차: 주차 분석 로직 개발 (Consumer, Algorithm, Kotest)**](Unit2/Week2.md)
- [**3주차: 고도화 및 데이터 저장 (Async DB, Optimization)**](Unit2/Week3.md)

---
- 상위 문서: [Home](Home.md)
