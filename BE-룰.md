## 기술 스택
- Java11

- Spring Boot 2.7.4 
    - 오랜기간 사용되어 안전성이 검증되었고, 참고할 문서가 많습니다. 즉 문제가 나도 빠르게 해결할 수 있는 여지가 있습니다.
- Spring Data Jpa
    - 익숙하지는 않지만 기본적인 CRUD 쿼리를 따로 작성할 필요가 없습니다. 또한 프로덕션 코드에 SQL에 대한 의존성이 사라집니다.
    - 물론 비즈니스 로직이 복잡해질 수 있고 jdbcTemplate에 비해 성능이 떨어질 수 있습니다.
    - 하지만 기본적인 CRUD 작업이 많을 것으로 예상되고 백엔드 두 명이라는 제한 때문에 생산성을 높일 수 있는 JPA 선택

- MySQL
    - 오픈소스라 무료이며 참고할 수 있는 커뮤니티가 활성화되어 있습니다. 또한 팀원 모두에게 익숙한 DB라는 점에서 MySQL 선택
- Test
  - RestAssured
  - Testcontainer

## 코드 컨벤션
- 우아한 형제들 컨벤션
- 탭 및 들여쓰기
  - ![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/983fefe8-613f-4b99-8999-c0fa22d8593a)

## PR 관련
- PR은 작은단위로! 800-1000라인을 넘지 않도록 해보자~