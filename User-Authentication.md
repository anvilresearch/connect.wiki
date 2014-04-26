### Authorization Endpoints

Anvil Connect provides four authorization endpoints that can be used to obtain security tokens. Registered clients can choose among them according to their requirements. Each of the endpoints requires a set of valid OpenID Connect parameters:

* `response_type` determines the type of authorization flow
* `redirect_uri` is the client's callback endpoint
* `client_id` is the client's id
* `scope` specifies the scope of the authorization token that may be issued

In addition, server clients are required to authenticate with the client access token provided by the client registration endpoint.

#### /authorize

Use the `/authorize` endpoint to initiate authentication flows. Users that do not have an authenticated session with the authorization server will be redirected to `/signin`.

    GET /authorize
      ?response_type=code
      &client_id=3ae09536-db18-4de8-a68d-6539459702f0
      &redirect_uri=http%3A%2F%2F127.0.0.1%2Fcallback
      &scope=openid+profile HTTP/1.1
    Host: your.authorization.server


#### /signin and /signup

Clients can also direct users to the `/signin` or `/signup` endpoint. Once a user has established an authenticated session by signing in or signing up, these endpoints will behave the same as `/authorize`.

#### /connect/:provider

A user that wishes to sign in via a third party provider or to connect its third party account to an existing account on the authorization server can be directed to the `/connect/:provider` endpoint. Supported third party providers must be configured in advance.

    GET /connect/google
      ?response_type=code
      &client_id=3ae09536-db18-4de8-a68d-6539459702f0
      &redirect_uri=http%3A%2F%2F127.0.0.1%2Fcallback
      &scope=openid+profile HTTP/1.1
    Host: your.authorization.server

    HTTP/1.1 302 Moved Temporarily
    location: https://accounts.google.com/o/oauth2/auth
      ?response_type=code
      &redirect_uri=http%3A%2F%2F127.0.0.1%3A3000%2Fconnect%2Fgoogle%2Fcallback
      &scope=https%3A%2F%2Fwww.googleapis.com%2Fauth%2Fuserinfo.profile%20...
      &state=62caa29cd38f50327f62
      &client_id=875546373988.apps.googleusercontent.com




### Obtaining Consent

After a user is authenticated, the authorization server may prompt the user for explicit consent before redirecting to the client's `redirect_uri`. 

NOTE: With `trusted` clients, user consent is implied and the scope of authorization is predetermined.

    HTTP/1.1 302 Moved Temporarily
    location: /authorize
      ?response_type=code
      &client_id=3ae09536-db18-4de8-a68d-6539459702f0
      &redirect_uri=http%3A%2F%2F127.0.0.1%2Fcallback
      &scope=openid+profile




### Authorization Response

Web server and browser-based clients must implement a "callback" function that is invoked by visiting a URI at the client. This callback will receive authorization codes, security tokens and error messages.


### Exchanging Authorization Codes for Tokens


### Client Sessions
