# api/auth/me

#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    float latitude & float longitude
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": token // 
      "data": {
          "nearClientList":[
              { 
              "clientId": "...", // 사용자 아이디
              "clientName": "...", // 사용자 이름
              "clientLatitude": "...", // 사용자 별명
              "clientLongitude": "...", // 사용자 이메일
              "clientIp": "...", // 사용자 휴대폰 번호
              "clientMac": "..." // 사용자 포인트
              "clientLastSeen": "..." // 사용자 포인트
              } ..5개
          ]
      }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1