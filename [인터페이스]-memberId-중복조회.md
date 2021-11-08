### memberId 중복조회
---
* Request URI : /members/existence
* Request Http Method : GET
* Request Parameter : memberId
* Request URI sample : /members/existence?memberId=test
---
* Response Content-Type : application/json  
* Response body data

dept1 | dept2 | dept3 | description | value | note
---- | ---- | ---- | ---- | ---- | ----
timestamp |  |  | 응답일시 | string | yyyy-MM-dd HH24:mm:ss
| statusMessage | | | 상태메세지 | string | 
| data | | | 미사용여부 | boolean |

* Response sample  
{"timestamp":"2021-11-07 23:51:12","statusMessage":"인증에 성공하였습니다.","data":true}