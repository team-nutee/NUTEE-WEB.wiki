## 좋아요 삭제
> Context-type : application/json
```http
DELETE /api/post/:id/like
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
    "userId" : 2,
}
```
> Fail : 404 게시물이 없을 경우
```
     "message": "포스트가 존재하지 않습니다."
```