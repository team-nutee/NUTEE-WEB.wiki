## 비밀번호 확인
> Context-type : multipart/x-www-form-urlencoded
```http
POST /api/user/passwordcheck
```
### Request
> header
```json
{
	"Cookie":"쿠키 값",
}
```
> body
```json
{
	"password":"1234567",
}
```

### Response
> Success : 200
```json
{
     "message": "비밀번호가 확인이 완료되었습니다."
}
```
> Fail : 401 비밀번호가 일치하지 않을 경우
```
     "message": "비밀번호가 일치하지 않습니다."
```