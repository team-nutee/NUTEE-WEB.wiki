## 회원가입
> Context-type : application/json
```http
GET /api/user
```
### Request
```json
{
	"userId":"asdf123",
	"password":"123123",
	"nickname":"테스트닉네임",
	"schoolEmail":"1234567@office.skhu.ac.kr",
}
```

### Response
> Success : 200
```json
{
     "id":3,
     "nickname":"테스트닉네임",
     "userId":"asdf1234",
     "password":"$2a$12$si42oVB5p/1SX5kWQRCKFurVioedaX6qZ3BSEgnWyYNRXvCeq3uJq",
     "schoolEmail":"1234567@office.skhu.ac.kr",
     "updatedAt":"2020-03-01T07:32:03.624Z",
     "createdAt":"2020-03-01T07:32:03.624Z"
}
```
> Fail : 409 이미 사용하고 있는 아이디일 경우
```
     이미 사용중인 아이디입니다.
```
> Fail : 409 이미 사용하고 있는 닉네임일 경우
```
     이미 사용중인 닉네임입니다.
```