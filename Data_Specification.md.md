# 데이터 명세 및 통신 규격

## 1. Kafka 토픽 명세
| 토픽명 | 발행 (Producer) | 구독 (Consumer) | 데이터 내용 |
|:---|:---|:---|:---|
| `sensor-raw` | Unit 1 (Webots) | Unit 2 (Analysis) | 실시간 센서 원천 데이터 |
| `coaching-event` | Unit 2 (Analysis) | Unit 3 (Socket) | 분석된 코칭 리포트 |

### `sensor-raw` JSON 구조
```json
{
  "sensor_id": "front_left",
  "distance": 1.25,
  "timestamp": 1772179389841
}
```

## 2. WebSocket (STOMP) 데이터 규격
Unit 2에서 분석된 데이터를 Unit 3(프론트엔드)로 전송할 때 사용하는 DTO 구조입니다.

### CoachingData DTO (Kotlin)
```kotlin
data class CoachingData(
    val step: Int,             // 가이드 단계 (1~4)
    val coachingId: Int,       // 코칭 문구 ID (1~6)
    val steeringAngle: Int,    // 핸들 각도 (-540~540)
    val straight: Int,         // 이동 거리 (-30~30)
    val timestamp: Long,
    val front: Int,            // 전방 장애물 거리
    val back: Int,             // 후방 장애물 거리
    val left: Int,             // 좌측 장애물 거리
    val right: Int             // 우측 장애물 거리
)
```

## 3. 코칭 메시지 ID 정의
프론트엔드에서 `coachingId`에 따라 표시하는 메시지 매핑표입니다.
- **1**: "후방 충돌 위험!" (위험)
- **2**: "전방 충돌 위험!" (위험)
- **3**: "좌측 충돌 위험!" (위험)
- **4**: "우측 충돌 위험!" (위험)
- **5**: "속도를 줄이세요!" (위험)
- **6**: "양호" (정상 상태)

---
- 상위 문서: [Home](Home.md)
