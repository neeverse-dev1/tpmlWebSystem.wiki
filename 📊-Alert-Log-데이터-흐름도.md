# 📊 Alert Log 데이터 흐름도

```mermaid
graph TD
  A[센서 장비] --> B[DB 저장: equipment_data_log]
  B --> C[임계값 비교 로직]
  C -->|초과| D[Alert Log 생성]
  D --> E[logs 테이블 기록]
  E --> F[관리자 페이지 알림 표시]
```

## ✅ 흐름 설명

- 센서 장비가 데이터를 전송

- DB에 저장된 값이 임계값 기준과 비교됨

- 초과/이탈 시 Alert Log 생성

- logs 테이블에 기록되고 관리자 페이지에 표시됨

## 📄 Alert Log 설계 요약서

### 📌 목적

- 업체 요청에 따라 장비 이상 상태를 실시간으로 감지하고 기록하기 위한 Alert Log 기능을 정의함.

##📦 필요한 데이터

|항목|	설명
|---|---|
|장비 ID|	이상 발생 장비 식별용|
|센서값|	실시간 측정값
|임계값 기준|	초과/이탈 판단 기준값
|발생 시간|	Alert 발생 시점
|상태|	초과 / 미달 / 정상
|IP / 위치|	(선택) 발생 위치 추적용
|사용자 ID|	(선택) 담당자 추적용

## ⚙️ 임계값 기준 정의

- 기준값은 장비별로 설정 가능

- 예시:

    온도 > 80℃ → Alert

    압력 < 10psi → Alert

    진동 > 5mm/s → Alert

## 🧠 Alert 판단 로직 예시

```js
if (sensorValue > threshold.max || sensorValue < threshold.min) {
  createAlertLog(equipmentId, sensorValue, threshold, timestamp);
}

```

## 📺 관리자 페이지 표시 예시

- 최근 Alert 목록
- 장비별 Alert 이력
- 센서별 Alert 통계
- 필터: 날짜, 장비, 센서 타입, 상태