# api/auth/me

#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    None

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": token // 
      "data": {
          "user":{ 
              "userId": "...", // 사용자 아이디
              "userName": "...", // 사용자 이름
              "userNickName": "...", // 사용자 별명
              "userMail": "...", // 사용자 이메일
              "userPhoneNumber": "...", // 사용자 휴대폰 번호
              "userPoint": "..." // 사용자 포인트
           }
          "token": //~~
          "ttl":2018-11-22 12:32:11
      }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1