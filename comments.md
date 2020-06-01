## 댓글 보기
> Context-type : application/json
```http
GET /api/post/:id/comments
```
### Request
```json
{
	"id": 2,
        "limit": 10,
        "offset": 1
}
```

### Response
> Success : 200
```json
{
    "id": 2,
    "content": "안녕하세요",
    "isDeleted": false,
    "createdAt": "2020-03-19T05:58:20.000Z",
    "updatedAt": "2020-03-19T06:06:31.000Z",
    "UserId": "1",
    "PostId": "2",
    "ParentId": "null",
    "User": {
        "id": 1,
        "nickname": "aaa",
        "Img": {
            "src": "123.jpg",
        }
    }
}
```
> Fail : 404 포스트가 없을 경우
```
     "message": "포스트가 존재하지 않습니다."
```