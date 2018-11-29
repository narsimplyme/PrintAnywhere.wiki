# api/users/{userId}

#### type: Put

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT
    ```

  - body

    ```
    {
        "printCount": "...", // 
        "clientId": "...", // 
        "userId": "...", // 
        "fileId": "...", // 
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": "..." // 새로운 JWT
  }
  ```

- ( message, error ) 

  ex) "비밀번호가 틀립니다.", -1 / "새로운 비밀번호가 다릅니다.", -2

- edit memo


  성공적으로 프린트를했을때 호출해주면 될듯