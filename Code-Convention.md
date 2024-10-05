## Base Convention
- 검증은 일괄적으로 `@Valid` 이용 수행
- 클래스 레벨 어노테이션은 길이 순서대로 작성


## 패키지 구조
- 도메인 기준 top-down 패키지 구조
    - 각 기능, 도메인별로 관련 코드가 모여 있어 기능 단위 개발 용이
    - 기능 간의 의존성 명확히 구분해 관리 가능
```
com.mycompany.myapp
├── user
│   ├── controller
│   ├── service
│   ├── repository
│   └── domain
├── product
    ├── controller
    ├── service
    ├── repository
    └── domain
```

## DTO 네이밍 룰
- prefix : 도메인(ex. `User`, `Post`)
- infix : 용도(ex. `Profile`, `Create`)
- postfix : Request, Response