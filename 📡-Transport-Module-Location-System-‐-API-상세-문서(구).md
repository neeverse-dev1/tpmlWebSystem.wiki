# 📡 Transport Module Location System - API 상세 문서

냉장 차량의 모듈 데이터를 수집하여 실시간 모니터링하는 시스템의 API 명세입니다.

---

## 🔧 API 개요

- **Method**: `GET`
- **Endpoint**: `/api/data`
- **주기적 호출**: 게이트웨이에서 일정 주기로 호출 (예: 5초 간격)

---

## 📥 요청 파라미터 설명

| 파라미터 | 타입 | 설명 | 예시 |
|----------|------|------|------|
| `gateway` | string | 게이트웨이 ID, 온도, 압력 | `gw01,2.5,101` |
| `s_time` | string | 데이터 수신 시간 (YYMMDDhhmmss) | `20250912173200` |
| `gps_lat` | float | 위도 | `37.123456` |
| `gps_long` | float | 경도 | `126.987654` |
| `s_term` | int | 전송 주기 (초 단위) | `5` |
| `ds` | string | 모듈 데이터 (복수 모듈 `|`로 구분) | `m01,-4.5,103,1.5,10,1|m02,-3.2,101,1.2,9,1` |

---

## 📤 ds 파라미터 구조

> mID,온도,압력,배터리,기타1,기타2


- 여러 모듈은 `|`로 구분
- 예시: `m01,-4.5,103,1.5,10,1|m02,-3.2,101,1.2,9,1`

---

## 🔁 데이터 흐름 (Flow)

```mermaid
graph TD
    A["게이트웨이 장비"] --> B["API 호출 (GET)"]
    B --> C["프론트엔드 JS - api.js"]
    C --> D["Dashboard: 지도 및 센서 차트"]
    C --> E["장비 리스트: 상태 표시"]
    C --> F["로그 페이지: 테이블 필터링"]
    C --> G["통계 페이지: 전송량 시각화"]
    B -.-> H["백엔드 서버 (옵션)"]
    H -.-> I["DB 저장 (옵션)"]
```

- 게이트웨이는 센서값을 수집 후 API 호출
- 프론트엔드는 api.js에서 데이터를 파싱하여 각 페이지에 전달
- 실시간 갱신은 setInterval로 주기적 호출

🔧 장비 등록 Flow

```mermaid
sequenceDiagram
    participant 사용자
    participant 웹페이지 (equipment.html)
    participant 프론트 JS (equipment.js)
    participant 백엔드 서버 (옵션)
    participant DB (옵션)

    사용자->>웹페이지: 장비 정보 입력
    웹페이지->>프론트 JS: 등록 버튼 클릭
    프론트 JS->>백엔드 서버: POST /equipment (장비 정보 전송)
    백엔드 서버-->>DB: 장비 정보 저장
    백엔드 서버-->>프론트 JS: 등록 성공 응답
    프론트 JS->>웹페이지: 등록 완료 메시지 표시
```

⚠️ 백엔드/DB는 옵션이므로, 프론트에서만 처리할 경우 equipment.js에서 로컬 상태로 관리


👤 사용자 등록 Flow

```mermaid
sequenceDiagram
    participant 사용자
    participant 웹페이지 (login.html)
    participant 프론트 JS (login.js)
    participant 백엔드 서버 (옵션)
    participant DB (옵션)

    사용자->>웹페이지: 이름/ID/비밀번호 입력
    웹페이지->>프론트 JS: 가입 버튼 클릭
    프론트 JS->>백엔드 서버: POST /user/register
    백엔드 서버-->>DB: 사용자 정보 저장
    백엔드 서버-->>프론트 JS: 가입 성공 응답
    프론트 JS->>웹페이지: 로그인 화면으로 이동
```

📝 사용자 등록은 필수가 아니지만, 추후 사용자별 장비 관리나 로그 필터링에 활용 가능



🧪 예시 호출

```bash
GET /api/data?gateway=gw01,2.5,101&s_time=20250912173200&gps_lat=37.123456&gps_long=126.987654&s_term=5&ds=m01,-4.5,103,1.5,10,1|m02,-3.2,101,1.2,9,1
```

📎 참고 사항
- 응답 형식은 백엔드에서 정의 (예: JSON 예상)
- 에러 처리: 잘못된 파라미터 또는 누락 시 HTTP 400 반환
- 데이터 누적은 통계 페이지에서 시각화
