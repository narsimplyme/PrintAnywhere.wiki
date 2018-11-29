#### type: PUT

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT
    ```

  - body //모든값을 다 보내줘야됨 - 수정안되는값은 원래있던값을 넣어서

    ```
    {
        "reserveId":".."//PK아이디
        "userId": "...", // 현재 사용자 아이디
        "fileId": "...", // 
        "clientId": "...", // 
        "reserveTime": "...", // 예약시간 날짜 FORMAT(2018-11-28 22:13:22)
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": "..." //
  }
  ```

- ( message, error ) 

  ex) "비밀번호가 틀립니다.", -1 / "새로운 비밀번호가 다릅니다.", -2

- edit memo

