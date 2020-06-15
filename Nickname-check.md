## 닉네임 확인
> Context-type : application/json
```http
POST /api/user/nicknamecheck
```
### Request
> body
```json
{
	"nickname":"asdf123",
}
```

### Response
> Success : 200
```json

     닉네임 중복체크 성공.

```
> Fail : 401 로그인 에러
```
     현재 로그인 중입니다.
```
> Fail : 409 이미 사용하고 있는 닉네임일 경우
```
     이미 사용중인 닉네임입니다.
```