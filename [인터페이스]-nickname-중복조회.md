### nickname 중복조회
---
* Request URI : /members/existence
* Request Http Method : GET
* Request Parameter : nickname
* Request URI sample : /members/existence?nickname=테스터
---
* Response Content-Type : application/json  
1. Response body data (200 Ok)

| dept1         | dept2 | dept3 | description | value   | note
| ------------- | ----- | ----- | ----------- | ------- | ----------------------
| timestamp     |       |       | 응답일시     | string  | yyyy-MM-dd HH24:mm:ss
| statusMessage |       |       | 상태메세지   | string  | 
| data          |       |       | 미사용여부   | boolean |

* Response sample  
{"timestamp":"2021-11-16 01:10:05","statusMessage":"인증에 성공하였습니다."}

2. Response body data (400 Bad Request)

| dept1         | dept2     | dept3 | description | value   | note
| ------------- | --------- | ----- | ----------- | ------- | ----------------------
| timestamp     |           |       | 응답일시     | string  | yyyy-MM-dd HH24:mm:ss
| statusMessage |           |       | 상태메세지   | string  | 
| data          |           |       | 응답데이터   | object  |
|               | errorCode |       | 에러코드     | string  |

* Response sample  
{"timestamp":"2021-11-16 01:10:04","statusMessage":"사용할 수 없는 닉네임 입니다.","data":{"errorCode":"VALID_FAIL_002"}}