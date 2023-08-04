|메서드|URL|
|--|--|
|POST|/users/join|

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

## Status

|Status|상황|
|--|--|
|200|회원가입 성공|
|404|이메일 형식에 맞지 않을 경우(@가 포함 X)|
|404|패스워드 형식에 맞지 않을 경우(8자 미만)|