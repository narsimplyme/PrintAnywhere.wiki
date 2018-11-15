# api/auth/signin

#### type: Post

- #### Request

  - header

    None

  - body

    ```
    {
        "userId": "...", // 사용자 아이디
        "userPw": "..." // 사용자 암호
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": "..." // JWT
      "data":null
  }
  ```

- ( message, error ) 

  ex) "아이디와 비밀번호를 확인해 주십시오.", -1