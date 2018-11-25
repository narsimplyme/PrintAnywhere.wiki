#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    userId: "..." //  userId get방식으로 전송
    ```
- #### Response

  ```
  {
      "success": true, // 성공 여부 bool [true이면 아이디 생성가능(중복x) false면 다른아이디로 생성(중복o)]
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": null // 
      "data": {}
      }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1