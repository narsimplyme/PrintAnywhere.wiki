#### type: Post

- #### Request

  - header

    ```
 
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

- editmemo
 
  true오면 정상적으로 업로드된거, 따로 db에 file정보를 저장하지는 않음
  파일 잘 올라갔나 확인해보고싶으면, ftp로접속해보면 될듯
  아이디는 동일 , 비밀번호는 짱절미01