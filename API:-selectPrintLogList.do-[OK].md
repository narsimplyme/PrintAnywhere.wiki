#### type: GET

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT
    ```

  - body

    ```

        "startPoint"= 숫자 & endPoint = 숫자 // 로그를 볼 시작튜플위치 끝 튜플위치
    
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": {
          "PrintLogList":[{
              프린트로그 객체들...
           }]
      }
  }
  ```

- ( message, error ) 

  ex) "비밀번호가 틀립니다.", -1 / "새로운 비밀번호가 다릅니다.", -2

- edit memo

  요청 body 에 회원 아이디도 같이 넣어줘야 할것같음, token값 seed에 id가 필요해서 / 사용자 비밀번호 해쉬화는 제외하자
  이부분도 굳이 비밀번호입력한게 서로 다르면, 서버로 통신까지 할 필요없이 js단에서 처리하고 userNewPwConfirm는 안보내도 될것같다
 

  헤더에 이미 인증정보가 있기때문에 업데이트 과정에서 굳이 현재비밀번호가 맞는지 체크하지는 않음
  새로운 비밀번호가 1자리 이상의 길이를 가지면 새 번호를 입력했다고 가정하고 변경