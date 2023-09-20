
![image](https://github.com/masters2023-project-03-second-hand/second-hand-max-be-b/assets/66981851/283b2a44-f18b-4b00-b333-446444f9380d)

- item 테이블
  - view_count, chat_count, wish_count 모두 다른 테이블과 JOIN하여 컬럼 수를 셀 수 있지만 JOIN 할 테이블이 너무 많아지고 빈번하게 사용될 아이템 조회쿼리가 복잡해질 것을 예상해 따로 카운트 컬럼을 둔다.