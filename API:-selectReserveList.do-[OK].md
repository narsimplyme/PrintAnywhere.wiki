# api/users/{userId}

#### type: GET

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT
    ```

  - body

    ```
   
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": {
        "reserveList":[{
            현재시간보다 늦은시간의 예약테이블 객체들...
         }]
  }
  ```

- ( message, error ) 

  ex) "비밀번호가 틀립니다.", -1 / "새로운 비밀번호가 다릅니다.", -2

- edit memo