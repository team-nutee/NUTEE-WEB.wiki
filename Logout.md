## 로그아웃
> Context-type : application/json
```http
POST /api/user/logout
```
### Request
> header
```json
{
	"Cookie":"쿠키 값",
}
```

### Response
> Success : 200
```json
{
    "message": "logout 성공"
}
```
> Fail : 401 로그인을 하지 않았을 때
```
{
    "message": "로그인이 필요합니다."
}
```