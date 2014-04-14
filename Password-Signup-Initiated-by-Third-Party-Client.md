#### Requirements

* should provision a user account based on form submission
* should hash the user's password
* should issue security tokens
* should result in browser session with OP
* should result in RP session

#### User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign up
     And I submit valid email and password credentials
    Then I should be prompted to authorize the RP
    When I consent
    Then I should be redirected to the RP
     And I should be authenticated
  
#### Authorization Code Flow  
   
##### Example

1. User arrives at OP `/authorize` endpoint by User-Agent request or redirect

        GET /authorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj HTTP/1.1
        Host: server.example.com 

2. OP redirects unauthenticated request to `/signin` page

        HTTP/1.1 302 Found
        Location: https://server.example.org/signin?target=
          https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj

3. User follows "Signup" link

        GET /signup?target=
          https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2MjHTTP/1.1 
        Host: server.example.com 

4. User submit email, password, and optional info to `/signup` endpoint

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        username=smith@anvil.io
        &password=1337secret
        &target=https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj 

5. OP hashes password and provisions user
 
6. OP redirects to GET `/authorize` endpoint (with original query)

        HTTP/1.1 302 Found
        Location: https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj

7. User submits consent

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        response_type=id_token%20token
        &client_id=s6BhdRkqt3
        &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
        &scope=openid%20profile
        &state=af0ifjsldkj
        &nonce=n-0S6_WzA2Mj HTTP/1.1
        &authorize=true                              // non-normative
        Host: server.example.com 

8. OP issues Authorization Code

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb?
          code=SplxlOBeZQQYbYS6WxSbIA
          &state=af0ifjsldkj

9. RP<sub>3</sub> requests ID/Access Tokens from `/token` endpoint

        POST /token HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
        grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb

10. OP issues ID Token (and Access Token?)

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


11. RP<sub>3</sub> establishes session independent of OP. 





#### Implicit Flow

##### Additional requirements

* should result in a browser session for RP<sub>3</sub>
  * ID Token
  * Access Token
  * encrypted in localStorage
  * decryption key in cookie


##### Example 

1. User arrives at OP `/authorize` endpoint by User-Agent request or redirect

        GET /authorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj HTTP/1.1
        Host: server.example.com


2. OP redirects unauthenticated request to `/signin` page

        HTTP/1.1 302 Found
        Location: https://server.example.org/signin?target=
          https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj

3. User follows "Signup" link

        GET /signup?target=
          https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2MjHTTP/1.1 
        Host: server.example.com 

4. User submit email, password, and optional info to `/signup` endpoint

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        username=smith@anvil.io
        &password=1337secret
        &target=https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj 

5. OP hashes password and provisions user
 
6. OP redirects to GET `/authorize` endpoint (with original query)

        HTTP/1.1 302 Found
        Location: https%3A%2F%2Fserver.example.org%2Fauthorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj

7. User submits consent

        POST /signup HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        response_type=id_token%20token
        &client_id=s6BhdRkqt3
        &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
        &scope=openid%20profile
        &state=af0ifjsldkj
        &nonce=n-0S6_WzA2Mj HTTP/1.1
        &authorize=true                              // non-normative
        Host: server.example.com 


8. OP issues ID/Access Tokens

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb#
          access_token=SlAV32hkKG
          &token_type=bearer
          &id_token=eyJ0 ... NiJ9.eyJ1c ... I6IjIifX0.DeWt4Qu ... ZXso
          &expires_in=3600
          &state=af0ifjsldkj
 
9. RP<sub>3</sub> initializes session in browser
    1. verify signatures and decode tokens
    2. query `/userinfo` endpoint
    3. encrypt tokens with cookie secret?
    4. store encrypted tokens in localStorage?
