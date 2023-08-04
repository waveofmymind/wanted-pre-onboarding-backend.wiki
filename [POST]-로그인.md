|메서드|URL|
|--|--|
|POST|/users/login|

## Request

### Header
```
{
    "Content-Type": "application/json",
}
```
### Body
```
{
    "email" : "example@example.com",
    "password" : "12345678"
}
```

## Response

```
{
    "accessToken": "Bearer + token"
}
```

## Status

|Status|상황|
|--|--|
|200|로그인 성공|
|404|없는 이메일로 로그인을 시도한 경우|
|401|모든 형식에 맞지만 비밀번호가 틀린 경우|
|404|이메일 형식에 맞지 않을 경우(@가 포함 X)|
|404|패스워드 형식에 맞지 않을 경우(8자 미만)|