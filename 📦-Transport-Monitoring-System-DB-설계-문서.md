# 📦 Transport Monitoring System DB 설계 문서

## 👤 users

- 사용자 계정 정보를 저장하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
userid | VARCHAR(50) | PRIMARY KEY | 사용자의 고유 식별자
username | VARCHAR(100) | NOT NULL | 사용자 이름
email | VARCHAR(100) |   | 이메일 주소
password | VARCHAR(255) | NOT NULL | 암호화된 비밀번호
phone | VARCHAR(20) |   | 전화번호
expire_time | BIGINT |   | 계정 만료 시간 (타임스탬프)
img_path | VARCHAR(255) |   | 프로필 이미지 경로
lastip | VARCHAR(45) |   | 마지막 접속 IP 주소
role | VARCHAR(20) | DEFAULT 'admin' | 사용자 역할 (기본값: 'admin')
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시
updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 수정일시

## 🏭 equipment

- 관리하는 장비의 기본 정보를 저장하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
equipment_id | VARCHAR(50) | PRIMARY KEY | 장비의 고유 식별자
model_name | VARCHAR(100) |   | 장비 모델명
gps_lat | FLOAT |   | 현재 GPS 위도
gps_long | FLOAT |   | 현재 GPS 경도
etc | VARCHAR(100) |   | 기타 정보
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시
updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 수정일시

## 📜 logs

- 사용자의 행동 로그를 기록하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
id | SERIAL | PRIMARY KEY | 로그 고유 번호 (자동 증가)
userid | VARCHAR(50) | FOREIGN KEY (-> users) | 행위를 수행한 사용자 ID
action | TEXT |   | 수행한 행동 내용
ip_address | VARCHAR(45) |   | 접속 IP 주소
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시

## 🚨 alert

- 장비에서 발생한 알림을 저장하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
id | SERIAL | PRIMARY KEY | 알림 고유 번호 (자동 증가)
equipment_id | VARCHAR(50) | FOREIGN KEY (-> equipment) | 알림이 발생한 장비 ID
message | TEXT |   | 알림 메시지 내용
level | VARCHAR(20) |   | 알림 수준 (예: 'info', 'warning')
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시

## 📈 equipment_data_log

- 장비로부터 수집된 시계열 데이터를 기록하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
id | SERIAL | PRIMARY KEY | 데이터 로그 고유 번호 (자동 증가)
equipment_id | VARCHAR(50) | FOREIGN KEY (-> equipment) | 데이터를 보낸 장비 ID
gps_lat | FLOAT |   | 측정 시점의 GPS 위도
gps_long | FLOAT |   | 측정 시점의 GPS 경도
temperature | FLOAT |   | 온도
humidity | INT |   | 습도
pressure | FLOAT |   | 압력
timestamp | BIGINT |   | 데이터 측정 시점 (타임스탬프)
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시

## 📦 dashboard_grid

- 대시보드 화면의 그리드 레이아웃과 표시 정보를 저장하는 테이블

컬럼명 | 데이터 타입 | 제약 조건 및 키 | 설명
-- | -- | -- | --
id | SERIAL | PRIMARY KEY | 그리드 항목 고유 번호 (자동 증가)
grid_index | INT | UNIQUE | 대시보드 내 그리드의 위치 인덱스
equipment_id | VARCHAR(50) |   | 표시할 장비 ID
view_type | VARCHAR(20) |   | 뷰 타입 (예: 'map', 'chart')
title | VARCHAR(100) |   | 그리드 항목의 제목
created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 생성일시

## 📘ERD

```mermaid
erDiagram
    users {
        VARCHAR(50) userid PK
        VARCHAR(100) username
        VARCHAR(100) email
        VARCHAR(255) password
        VARCHAR(20) phone
        BIGINT expire_time
        VARCHAR(255) img_path
        VARCHAR(45) lastip
        VARCHAR(20) role
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    equipment {
        VARCHAR(50) equipment_id PK
        VARCHAR(100) model_name
        FLOAT gps_lat
        FLOAT gps_long
        VARCHAR(100) etc
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    logs {
        SERIAL id PK
        VARCHAR(50) userid FK
        TEXT action
        VARCHAR(45) ip_address
        TIMESTAMP created_at
    }

    alert {
        SERIAL id PK
        VARCHAR(50) equipment_id FK
        TEXT message
        VARCHAR(20) level
        TIMESTAMP created_at
    }

    equipment_data_log {
        SERIAL id PK
        VARCHAR(50) equipment_id FK
        FLOAT gps_lat
        FLOAT gps_long
        FLOAT temperature
        INT humidity
        FLOAT pressure
        BIGINT timestamp
        TIMESTAMP created_at
    }

    dashboard_grid {
        SERIAL id PK
        INT grid_index "UNIQUE"
        VARCHAR(50) equipment_id
        VARCHAR(20) view_type
        VARCHAR(100) title
        TIMESTAMP created_at
    }

    users ||--o{ logs : "writes"
    equipment ||--o{ alert : "triggers"
    equipment ||--o{ equipment_data_log : "records"
    equipment ||--o{ dashboard_grid : "displays on"
```