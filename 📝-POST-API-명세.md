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
