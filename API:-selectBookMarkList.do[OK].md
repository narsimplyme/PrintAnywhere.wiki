# api/auth/me

#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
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
      "token": token // 
      "data": {
          "bookMarkList":[
              { 
              "clientId": "...", // 
              "userId": "...", //           
              } ....N개
          ]
      }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1


- #### ( bookmark delete DB query 정상 작동함 user_id varchar, client_id int ) 

DELETE FROM bookmark WHERE user_id = #{userId} and client_id = #{clientId};
COMMIT;