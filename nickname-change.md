## 닉네임 변경
> Context-type : application/json
```http
PATCH /api/user/nickname
```
### Request
> header
```json

	"cookie": "쿠키 값",

```
> body
```json
{
	"nickname": "김은우",
}
```

### Response
> Success : 200
```json

     "김은우"

```
> Fail : 409 이미 사용중인 닉네임일 경우
```
     "message":"이미 사용중인 닉네임입니다."
```