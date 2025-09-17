## 1. 장비 등록 API

- **Endpoint**: `/api/equipment/data`
- **Method**: `POST`
- **Content-Type**: `application/json`

- 장비등록을 한 다음에 API 사용 가능

### 📥 요청 바디 예시

```json
{
  "equipment_id": "UMV10001", # 장비 ID
  "temperature": 28.5,
  "humidity": 51,
  "pressure": 1013.2,
  "gps_lat": 37.6123,
  "gps_long": 126.8321,
  "timestamp": "20250914141530"
}
```

### 📤 응답 예시

```json
{
    "success": true
}
```

```json
{
    "success": false,
    "error": "데이터 저장 실패"
}
```

## 🔁 등록 Flow 요약

```mermaid
sequenceDiagram
    participant 장비
    participant 프론트 JS
    participant 백엔드
    participant DB

    장비->>프론트 JS: 등록 정보 입력
    프론트 JS->>백엔드: POST 요청 전송
    백엔드->>DB: 정보 저장
    DB-->>백엔드: 저장 완료
    백엔드-->>프론트 JS: 성공 응답
    프론트 JS->>사용자: 완료 메시지 표시
```