#### type: GET

- #### Request

  - header

   

  - body

    ```
    {"clientId": "..." }

   ```

- #### Response

  ```
  {
      "success": true, // 성공 여부 bool
      "message": null, // 에러 발생시 메시지
      "errors": null, // 에러 코드
      "data": {
        "reserveList":[{
            현재시간보다 늦은시간의 예약테이블 객체들...
         }]
  }
  ```

- ( message, error ) 

  ex) "비밀번호가 틀립니다.", -1 / "새로운 비밀번호가 다릅니다.", -2

- edit memo


  이거 어제새벽에 짜놨던건데 오늘 아침에 얘기한게 clientId를 주는게아니라 헤더에 mac주소를 넣는거였지??
  근데 생각해보니깐 mac주소도 고정값이고 client도 고정값이고..
  사용자처럼 지속적으로 바뀌는 token을 줄려면 지속적으로 refresh하는 걸 추가적으로 만들어야하나??

  일단 이건 selectReserveList.do와 다르게 token없이 예약정보 리스트를 받을 수 있는거 (현재시간 기준 보다 늦은 
  시간의 예약정보)

  이것도 근데 만약 클라이언트가 정보를 받아가면 테이블에서 받아간 튜플 다 지워야하나?? 흠...
  근데 그럼 사용자가 웹이나 모바일에서 예약정보를 받아볼수가없는데..좀 생각해봐야할듯 
  아니면 is_get_client같은 컬럼 하나만들어서 처리하는방법도 있겠네..

  추가적으로 이 API로 통신하면 Client테이블에 last_seen 컬럼값이 변경됨
