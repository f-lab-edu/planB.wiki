### 회원기본정보 (tbl_members)
---

| name      | type         | primary key | foreign key |not null | unique | auto inc | default           | comment |
| --------- | ------------ | ----------- | ----------- | ------- | ------ | -------- | ----------------- | ------- |
| id        | bigint       | Y           |             | Y       | Y      | Y        |                   | ID      |
| member_id | varchar(24)  |             |             | Y       | Y      |          |                   | 사용자ID |
| passwd    | varchar(60)  |             |             | Y       |        |          |                   | 비밀번호 |
| nickname  | varchar(48)  |             |             | Y       | Y      |          |                   | 닉네임   |
| tel       | varchar(11)  |             |             | Y       |        |          |                   | 전화번호 |
| email     | varchar(100) |             |             |         |        |          |                   | 이메일   |
| reg_dt    | timestamp    |             |             | Y       |        |          | current_timestamp | 등록일시 |
| mod_dt    | timestamp    |             |             | Y       |        |          | current_timestamp | 수정일시 |