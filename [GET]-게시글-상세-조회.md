|메서드|URL|
|--|--|
|GET|/articles/{articleId}|

## Request

### Header
```
{
    "Content-Type": "application/json",
}
```
### Body
```
조회시 바디 불필요
```

## Response
```
{
    "user_email": "작성자 이메일",
    "created_at": "게시글 작성 시간",
    "id": 게시글 id,
    "title": "게시글 제목",
    "content": "게시글 내용"
}
```

## Status

|Status|상황|
|--|--|
|200|게시글 상세조회 성공|
|404|요청 id에 해당하는 게시글이 없는 경우|

