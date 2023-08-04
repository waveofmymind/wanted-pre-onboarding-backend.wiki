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
## Response

{
    "article_id" : "1(example)"
}

## Status

|Status|상황|
|--|--|
|200|게시글 삭제 성공|
|400|토큰 유효기간이 지난 경우|
|401|토큰이 형식이 맞지 않거나, 없는 경우|
|401|토큰이 게시글 작성자와 일치하지 않는 경우|
|404|요청 id에 해당하는 게시글이 없는 경우|

