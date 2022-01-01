### 가게정보 (tbl_shop_info)
---

| name                 | type         | primary key | foreign key |not null | unique | auto inc | default           | comment        |
| -------------------- | ------------ | ----------- | ----------- | ------- | ------ | -------- | ----------------- | -------------- |
| id                   | bigint       | Y           |             | Y       | Y      | Y        |                   | ID             |
| business_id          | varchar(100) |             | Y           | Y       | Y      |          |                   | 사업자정보 ID   |
| operation_start_time | char(4)      |             |             | Y       |        |          |                   | 영업시작시간    |
| operation_end_time   | char(4)      |             |             | Y       |        |          |                   | 영업종료시간    |
| day_off              | varchar(100) |             |             | Y       |        |          |                   | 휴무일          |
| delivery_area        | varchar(200) |             |             | Y       |        |          |                   | 배달지역        |
| min_cooking_time     | char(2)      |             |             | Y       |        |          |                   | 최소조리시간    |
| max_cooking_time     | char(2)      |             |             | Y       |        |          |                   | 최대조리시간    |
| tip                  | int          |             |             | Y       |        |          |                   | 배달팁          |
| introduction         | text         |             |             |         |        |          |                   | 가게소개        |
| reg_dt               | timestamp    |             |             | Y       |        |          | current_timestamp | 등록일시        |
| mod_dt               | timestamp    |             |             | Y       |        |          | current_timestamp | 수정일시        |

---
* business_id on delete casecade