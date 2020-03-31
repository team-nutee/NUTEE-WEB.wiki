## followings
> Context-type : application/json
```http
GET /api/user/:id/followings?offset=${offset}&limit=${limit}
```
### Request
> header
```json
{
      "Cookie": "쿠키 값"
}
```

### Response
> Success : 200
```json
   user: {
       "id": 1, 
       "nickname": "aaa",
       "image": {
             "src": "123.jpg" 
       }
   },
```
