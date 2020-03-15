## 비밀번호 재발급
> Context-type : multipart/form-data
```http
POST /api/user/reissuance
```
### Request
```json
{
	"userId":"abc",
	"schoolEmail":"1234567@office.skhu.ac.kr",
}
```

### Response
> Success : 200
```json
{
     "message": "이메일 발송이 완료되었습니다."
}
```
> Fail : 401 아이디/이메일이 일치하지 않을 경우
```
     "message": "아이디/이메일이 일치하지 않습니다."
```
