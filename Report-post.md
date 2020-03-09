## 게시물 신고
> Context-type : application/json
```http
GET /api/post/:id/report
```
### Request
```json
{
	"content":"신고 사유",
	"PostId":"123",
}
```

### Response
> Success : 200
```json
{
     "123"
}
```