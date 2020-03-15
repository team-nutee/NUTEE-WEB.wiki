## OTP 인증번호 전송
> Content-type : application/json
```http
POST /api/user/otpsend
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
     "message":"입력하신 이메일로 OTP 인증번호가 발송되었습니다."
}
```
> Fail : 403 이미 가입된 이메일일 경우
```
     "message":"이미 가입된 이메일입니다."
```