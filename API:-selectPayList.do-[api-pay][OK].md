#### type: GET

- #### Request

  - header

    ```
    x-access-token: "..." // 사용자 JWT 토큰
    ```

  - body

    ```
    startPoint : 시작점 //int 0,1,...
    endPoint : 끝점  //int 1,2..
    /*음 이게 맞는지모르겠는 pay리스트가 내생각에는 게시판 형식같이 되지않나 싶어서 시작점, 끝점을 설정함(페이지 
     네이션 같은 부분 때문에)
      시작점을 1 끝점을 30으로하면 날짜기준 정렬뒤 첫번째 튜플부터 서른번째튜플까지 출력하는거*/
    ```

- #### Response

  ```
  {
    "success": true, // 성공 여부 bool
    "message": null, // 에러 발생시 메시지
    "errors": null, // 에러 코드
    "data": {
        "payList":[
         {pay객체...},{pay객체...},{pay객체...}...
         ]
     } // 
  }
  ```

- ( message, error ) 

  ex) "잘못된 접근입니다." or "로그인이 필요한 서비스입니다.", -1

- edit memo

 쿼리 끝점이 잘 안잡히네..일단 이부분은 내가 추후에 수정할게