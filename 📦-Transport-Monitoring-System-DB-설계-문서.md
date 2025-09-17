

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