### Configuration Endpoint

#### Request

    GET /.well-known/openid-configuration HTTP/1.1
    Host: your.authorization.server

#### Response

    {
      "issuer":"https://accounts.anvil.io",
      "authorization_endpoint":"https://accounts.anvil.io/authorize",
      "token_endpoint":"https://accounts.anvil.io/token",
      "userinfo_endpoint":"https://accounts.anvil.io/userinfo",
      "registration_endpoint":"https://accounts.anvil.io/register",
      "scopes_supported":["openid","profile"],
      "response_types_supported":["code","id_token token"],
      "subject_types_supported":["public"],
      "service_documentation":"http://github.com/christiansmith/anvil-connect/wiki"
    }