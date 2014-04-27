### UserInfo Endpoint

#### UserInfo Request

    GET /userinfo HTTP/1.1
    Host: your.authorization.server
    Authorization: Bearer SlAV32hkKG


#### UserInfo Response

    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "sub":"864c393b-053f-4df6-b477-4879d3666a6e",
      "name":"John Smith",
      "given_name":"John",
      "family_name":"Smith",
      "profile":"https://plus.google.com/+JohnSmith",
      "picture":"https://lh5.googleusercontent.com/***/photo.jpg",
      "email":"john.smith@example.com",
      "email_verified":true,
      "gender":"male",
      "locale":"en",
      "joined_at":1398460767489,
      "updated_at":1398488442216
    }