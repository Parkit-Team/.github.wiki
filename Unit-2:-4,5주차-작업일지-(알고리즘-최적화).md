## 03.19 목
- targetAngle을 step2은 -540, step3는 540로 변경
- targetDistance, currentDistance를 cm에서 m로 수정

## 03.23 월
- angle 오차 범위 +- 40 허용 (500까지)
- 시작점이 0이 아니라 3.59로 나오는 오류 수정 (x,y 좌표 기반 거리 로직 수정)
- 타임 스탬프 ISO-8601 문자열로 변경
- 다음 step으로 안넘어가는 문제 수정
- 레디스 세션 저장 후 초기화 안되는 문제 해결

## 03.26 목
- 정답데이터 csv 파일 교체
- EmebbedKafka를 활용해 Kafka producer를 mock으로 만들어서 analysis-service 젠킨스 CI의 테스트 코드 활성화
- 교체된 정답데이터에 맞춰 주차 코칭 알고리즘 조정