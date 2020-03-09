## 댓글 수정
> Context-type : application/json
```http
PATCH /api/post/:postId/comment/:id
```
### Request
> header
```json

	"cookie": "쿠키 값",

```
> body
```json
{
	"content":"안녕하세요",
}
```

### Response
> Success : 200
```json
{
     "content":"안녕하세요",
}
```
> Fail : 403 로그인 된 user id와 댓글 작성자의 id가 다를 때
```
     수정 할 권한이 없습니다.
```