# api/users/{userId}

#### type: Update

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT
    ```

  - body

    ```
    {
        "userPw": "...", // 현재 사용자 비밀번호 (hash 여부 선택)
        "userName": "...", // 사용자 이름
        "userNickName": "...", // 사용자 별명 (Null 여부 선택)
        "userMail": "...", // 사용자 이메일
        "userPhoneNumber": "...", // 사용자 휴대폰 번호
        "userNewPw": "...", // 새로운 사용자 비밀번호 (hash 여부 선택)
        "userNewPwConfirm": "..." // 새로운 사용자 비밀번호 확인 (hash 여부 선택)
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

