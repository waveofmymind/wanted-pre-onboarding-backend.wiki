|메서드|URL|
|--|--|
|PUT|/articles/{articleId}|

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
{
    "title" : "제목입니다.",
    "content" : "내용입니다."
}
```

PUT 요청이기 때문에 title, content 모두 필수

## Response

{
    "article_id" : "1(example)"
}

## Status

|Status|상황|
|--|--|
|200|게시글 수정 성공|
|400|제목, 내용 둘 중 하나라도 없는 경우|
|401|토큰이 형식이 맞지 않거나, 없는 경우|
|404|토큰 유효기간이 지난 경우|

