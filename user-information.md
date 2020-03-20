## 타인의 정보 불러오기 | iOS
> Context-type : application/json
```http
GET /api/user/:id
```
### Request
```json
{
        "id": 2,
}
```

### Response
> Success : 200
```json
{
    "id": 2,
    "nickname": "abc",
    "Posts": [
        {
            "id": 12
        },
        {
            "id": 13
        },
        {
            "id": 14
        },
        {
            "id": 15
        }
    ],
    "Followings": [],
    "Followers": [],
    "Image": null
}
```