## 게시물 신고
> Content-type : application/json
```http
POST /api/post/:id/report
```
### Request
```json
{
	"content":"신고 사유",
}
```

### Response
> Success : 200
```json
"1"
```