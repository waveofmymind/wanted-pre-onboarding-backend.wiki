|메서드|URL|쿼리 스트링|
|--|--|--|
|GET|/articles|page,size (안 보낼 경우 default 각각 0, 10)|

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
    "articles": [
        {
            "user_email": "작성자 이메일",
            "created_at": "게시글 작성 시간",
            "id": 게시글 id,
            "title": "게시글 제목",
            "content": "게시글 내용"
        },
        {
            "user_email": "작성자 이메일",
            "created_at": "게시글 작성 시간",
            "id": 게시글 id,
            "title": "게시글 제목",
            "content": "게시글 내용"
        },
        {
            "user_email": "작성자 이메일",
            "created_at": "게시글 작성 시간",
            "id": 게시글 id,
            "title": "게시글 제목",
            "content": "게시글 내용"
        },
        {
            "user_email": "작성자 이메일",
            "created_at": "게시글 작성 시간",
            "id": 게시글 id,
            "title": "게시글 제목",
            "content": "게시글 내용"
        },
}
```

응답 내용은 요청한 page와 size에 따라 상이

## Status

|Status|상황|
|--|--|
|200|게시글 상세조회 성공|

