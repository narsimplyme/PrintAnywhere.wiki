# api/auth/login

#### type: Post

#### -Request

```
{
    "userId": "...", // 사용자 아이디
    "userPw": "..." // 사용자 암호
}
```

#### -Response

```
{
    "success": true, // 성공 여부 bool
    "message": null, // 에러 발생시 메시지
    "errors": null, // 에러 코드
    "data": "..." // JWT
}
```

