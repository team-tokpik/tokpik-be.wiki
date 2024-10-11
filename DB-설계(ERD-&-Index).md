## DB 컨벤션
- 테이블 이름 복수형(`users`)
- 쿼리 작성 시 테이블/칼럼 이름 소문자, 나머지 대문자 작성
- 인덱스 규칙
```
-- 예시 : 사용자 테이블 생성
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    last_name VARCHAR(50),
    first_name VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- {UX || IDX}_{테이블 이름}_{인덱스에 포함된 칼럼들}

-- 단일 컬럼 인덱스
CREATE INDEX IDX_USERS_EMAIL ON users(email);

-- 고유 인덱스
CREATE UNIQUE INDEX UX_USERS_USERNAME ON users(username);

-- 복합 인덱스
CREATE INDEX IDX_USERS_LASTNAME_FIRSTNAME ON users(last_name, first_name);
```

## ERD

<img width="1130" alt="tokpik_erd" src="https://github.com/user-attachments/assets/a0b5062a-8893-4748-b027-78a584fced7c">
