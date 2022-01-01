### 리뷰정보 (tbl_review)
---

| name                 | type         | primary key | foreign key |not null | unique | auto inc | default           | comment        |
| -------------------- | ------------ | ----------- | ----------- | ------- | ------ | -------- | ----------------- | -------------- |
| id                   | bigint       | Y           |             | Y       | Y      | Y        |                   | ID             |
| business_id          | varchar(100) |             | Y           | Y       |        |          |                   | 사업자정보 ID   |
| star                 | char(1)      |             |             | Y       |        |          |                   | 별점           |
| review               | text         |             |             |         |        |          |                   | 리뷰           |
| member_id            | bigint       |             | Y           | Y       |        |          |                   | 회원기본정보 ID |
| reg_dt               | timestamp    |             |             | Y       |        |          | current_timestamp | 등록일시        |
| mod_dt               | timestamp    |             |             | Y       |        |          | current_timestamp | 수정일시        |

---
* business_id on delete casecade
* member_id on delete set null