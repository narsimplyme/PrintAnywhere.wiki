# api/users

#### type: Post

- #### Request

  - header

    None

  - body

    ```
    {
        "userId": "...", // 사용자 아이디
        "userPw": "...", // 사용자 비밀번호 (hash 여부 선택)
        "userPwConfirm": "...", // 사용자 비밀번호 확인 (hash 여부 선택)
        "userName": "...", // 사용자 이름
        "userNickName": "...", // 사용자 별명 (Null 여부 선택)
        "userMail": "...", // 사용자 이메일
        "userPhoneNumber": "..." // 사용자 휴대폰 번호
        "userPoint":"..." //유저포인트
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "token": "..."//JWT 토큰값
      "data": "..." // empty obj
  }
  ```

- ( message, error ) 

  ex) "아이디가 중복되었습니다.", -1

- editmemo

  point추가 비밀번호, 비밀번호 확인 일치여부는 클라이언트 단에서 확인해줄수있을까?