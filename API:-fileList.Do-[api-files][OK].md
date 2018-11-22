# api/files

#### type: Get

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    {
        "sizeOfList": "..." // 조회할 파일 개수
    }
    ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": {
          "fileList": [
              {
                  "fileId": "...", // 파일 Id
                  "fileName": "...", // 파일 이름
                  "fileType": "...", // 파일 확장자
                  "fileSize": "...", // 파일 사이즈
                  "fileUploadDate": "...", // 파일 업로드 날짜
              },
              {
                  "fileId": "...", // 파일 Id
                  "fileName": "...", // 파일 이름
                  "fileType": "...", // 파일 확장자
                  "fileSize": "...", // 파일 사이즈
                  "fileUploadDate": "...", // 파일 업로드 날짜
              },
          // ... 개수는 sizeOfList 만큼
      }
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1