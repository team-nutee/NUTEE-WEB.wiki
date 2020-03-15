## 아이디 찾기
> Content-type : text/html
```http
POST /api/user/findid
```
### Request
```json
{
	"schoolEmail":"asdf123@office.skhu.ac.kr",
}
```

### Response
> Success : 200
```json
{
     "message": "입력하신 이메일로 아이디가 발송되었습니다."
}
```
> Fail : 401 이메일이 존재하지 않을 경우
```
     "message": "존재하지 않는 이메일입니다."
```