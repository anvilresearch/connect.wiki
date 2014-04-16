#### Requirements

##### Anvil Connect Simple Password Registration:

* should require RP to be within the security realm of the authorization server
* should require RP to have prescribed scope of `openid`, `profile`, and `email`
* should require RP to have permission to assume consent
* should allow RP to be registered as `public` or `confidential` client type
* should provision a user account based on form submission
* should require a valid email
* should require a strong password
* should hash the user's password
* should issue ID Token
* should issue Access Token with openid, profile, and email scope
* should result in browser session with OP
* should result in RP session

#### Simple Registration User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign up
     And I submit valid email and password credentials
    Then I should be redirected to the RP
     And I should be authenticated


#### Authorization Code Flow Example

0. Register trusted client
0. **OPTIONAL** Navigate to authorize endpoint (and redirect to signin if unauthenticated)

        GET /authorize?
          response_type=code
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj HTTP/1.1
        Host: server.example.com 

1. User navigates or is redirected to the signup view with base64url encoded authorization request as target

        GET /signup?target=BASE64URL_ENCODED_AUTH_REQUEST HTTP/1.1
        Host: server.example.com 

2. User submits email and password credentials to signup endpoint

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        username=smith@anvil.io
        &password=1337secret
        &target=BASE64URL_ENCODED_AUTH_REQUEST

3. OP redirects to target

        HTTP/1.1 302 Found
        Location: BASE64URL_ENCODED_AUTH_REQUEST

4. OP issues authorization code

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb?
          code=SplxlOBeZQQYbYS6WxSbIA
          &state=af0ifjsldkj

5. RP requests security tokens

        POST /token HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
        grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb

6. OP issues tokens

        HTTP/1.1 200 OK
        Content-Type: application/json
          Cache-Control: no-store
          Pragma: no-cache

          {
           "access_token": "SlAV32hkKG",
           "token_type": "Bearer",
           "refresh_token": "8xLOxBtZp8",
           "expires_in": 3600,
           "id_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFlOWdkazcifQ.ewogImlzc
             yI6ICJodHRwOi8vc2VydmVyLmV4YW1wbGUuY29tIiwKICJzdWIiOiAiMjQ4Mjg5
             NzYxMDAxIiwKICJhdWQiOiAiczZCaGRSa3F0MyIsCiAibm9uY2UiOiAibi0wUzZ
             fV3pBMk1qIiwKICJleHAiOiAxMzExMjgxOTcwLAogImlhdCI6IDEzMTEyODA5Nz
             AKfQ.ggW8hZ1EuVLuxNuuIJKX_V8a_OMXzR0EHR9R6jgdqrOOF4daGU96Sr_P6q
             Jp6IcmD3HP99Obi1PRs-cwh3LO-p146waJ8IhehcwL7F09JdijmBqkvPeB2T9CJ
             NqeGpe-gccMg4vfKjkM8FcGvnzZUN4_KSP0aAp1tOJ1zZwgjxqGByKHiOtX7Tpd
             QyHE5lcMiKPXfEIQILVq0pc_E2DzL7emopWoaoZTF_m0_N0YzFC6g6EJbOEoRoS
             K5hoDalrcvRYLSrQAZZKflyuVCyixEoV9GfNQC3_osjzw2PAithfubEEBLuVVk4
             XUVrWOLrLl0nx7RkKU8NXNHq-rvKMzqg"
          }

7. RP establishes client-local session.

#### Implicit Flow Example

0. Register trusted client
0. OPTIONAL Navigate to authorize endpoint (and redirect to signin if unauthenticated)

        GET /authorize?
          response_type=idtoken%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj HTTP/1.1
        Host: server.example.com 

1. User navigates or is redirected to the signup view with base64url encoded authorization request as target

        GET /signup?target=BASE64URL_ENCODED_AUTH_REQUEST HTTP/1.1
        Host: server.example.com 

2. User submits email and password credentials to signup endpoint

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        username=smith@anvil.io
        &password=1337secret
        &target=BASE64URL_ENCODED_AUTH_REQUEST

3. OP redirects to target

        HTTP/1.1 302 Found
        Location: BASE64URL_ENCODED_AUTH_REQUEST

4. Issue tokens and redirect to client

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb#
          access_token=SlAV32hkKG
          &token_type=bearer
          &id_token=eyJ0 ... NiJ9.eyJ1c ... I6IjIifX0.DeWt4Qu ... ZXso
          &expires_in=3600
          &state=af0ifjsldkj

#### Hybrid Flow Example

