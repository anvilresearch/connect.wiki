### Token Verification Endpoint

#### Verification Request

    GET /token/verify?access_token=b6a29c713c1d824aaefe HTTP/1.1
    Host: your.authorization.server
    Authorization: Bearer eyJ***iJ9.eyJ***zfQ.Tmt***kd3

#### Verification Response

    HTTP/1.1 200 OK
    Content-Type: application/json
    Cache-Control: no-store
    Pragma: no-cache

    {
      "iss":"YOUR.AUTHORIZATION.SERVER",
      "sub":"USER.IDENTIFIER",
      "aud":"CLIENT.IDENTIFIER",
      "iat":1398699513686,
      "exp":1398703113686,
      "scope":"openid profile"
    }