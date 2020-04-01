## 아이디 확인
> Context-type : application/json
```http
POST /api/user/idcheck
```
### Request
> body
```json
{
	"userId":"asdf123",
}
```

### Response
> Success : 200
```json

     아이디 중복체크 성공.

```
> Fail : 401 로그인 에러
```
     현재 로그인 중입니다.
```
> Fail : 409 이미 사용하고 있는 아이디일 경우
```
     이미 사용중인 아이디입니다.
```