## 댓글 삭제
> Context-type : application/json
```http
DELETE /api/post/:postId/comment/:id
```
### Request
> header
```json
{
	"Cookie": "쿠키 값",
}
```
> body
```json
{

}
```

### Response
> Success : 200
```json
{
    "postId" : 2,
    "commentId" : 1
}
```
> Fail : 403 로그인 된 계정과 댓글의 유저 아이디가 다를 경우
```
     "삭제 할 권한이 없습니다."
```