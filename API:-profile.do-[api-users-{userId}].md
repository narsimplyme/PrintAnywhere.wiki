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
        "userId": "...", // 현재 사용자 아이디
        "userPw": "...", // 현재 사용자 비밀번호
        "userName": "...", // 사용자 이름
        "userNickName": "...", // 사용자 별명 (Null 여부 선택)
        "userMail": "...", // 사용자 이메일
        "userPhoneNumber": "...", // 사용자 휴대폰 번호
        "userNewPw": "...", // 새로운 사용자 비밀번호
        "userNewPwConfirm": "..." // 새로운 사용자 비밀번호 확인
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

  요청 body 에 회원 아이디도 같이 넣어줘야 할것같음, token값 seed에 id가 필요해서 / 사용자 비밀번호 해쉬화는 제외하자
  이부분도 굳이 비밀번호입력한게 서로 다르면, 서버로 통신까지 할 필요없이 js단에서 처리하고 userNewPwConfirm는 안보내도 될것같다

