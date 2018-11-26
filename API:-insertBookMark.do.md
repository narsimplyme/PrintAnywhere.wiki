# api/auth/me

#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    {
      "clientId" : //clientId filedelte에서 fileId주는 방식으로 주면됨, 참조키라 client테이블에 있는 번호로만 
                   입력가능
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": token // 
      "data": {  }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1