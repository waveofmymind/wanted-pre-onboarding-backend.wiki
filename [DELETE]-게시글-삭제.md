|메서드|URL|
|--|--|
|DELETE|/articles/{articleId}|

## Request

### Header
```
{
    "Content-Type": "application/json",
    "Authorization": "Bearer + token"
}
```
### Body
```
게시글 삭제시 불필요
```

PUT 요청이기 때문에 title, content 모두 필수

## Response

{
    "article_id" : "1(example)"
}

## Status

|Status|상황|
|--|--|
|200|게시글 삭제 성공|
|401|토큰이 형식이 맞지 않거나, 없는 경우|
|404|토큰 유효기간이 지난 경우|

