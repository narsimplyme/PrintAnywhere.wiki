# api/files/{fileId}

#### type: Post

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    key(or name) value - uploadFile
    multipart-formdata
    - fileStream
    - fileName
    - fileSize
    - fileExtension
    ```

- #### Response

  ```
  {
    "success": true, // 성공 여부 bool
    "message": null, // 에러 발생시 메시지
    "errors": null, // 에러 코드
    "data": null // 
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1