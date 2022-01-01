### 사업자정보 (tbl_business_info)
---

| name   | type         | primary key | foreign key |not null | unique | auto inc | default           | comment        |
| ------ | ------------ | ----------- | ----------- | ------- | ------ | -------- | ----------------- | -------------- |
| id     | bigint       | Y           |             | Y       | Y      | Y        |                   | ID             |
| name   | varchar(100) |             |             | Y       | Y      |          |                   | 상호명          |
| owner  | varchar(48)  |             |             | Y       |        |          |                   | 대표자명        |
| reg_no | char(12)     |             |             | Y       | Y      |          |                   | 사업자 등록번호  |
| addr   | varchar(200) |             |             | Y       |        |          |                   | 사업자 주소     |
| tel    | varchar(11)  |             |             | Y       |        |          |                   | 전화번호        |
| reg_dt    | timestamp |             |             | Y       |        |          | current_timestamp | 등록일시     |
| mod_dt    | timestamp |             |             | Y       |        |          | current_timestamp | 수정일시     |