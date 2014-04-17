#### Requirements

##### Anvil Connect Simple Third Party Registration:

* should require RP to be within the security realm of the authorization server
* should require RP to have prescribed scope of `openid`, `profile`, and `email`
* should require RP to have permission to assume consent
* should allow RP to be registered as `public` or `confidential` client type
* should provision a user account based on the user's third party provider profile
* should store security tokens issued by the third party provider
* should issue ID Token
* should issue Access Token with openid, profile, and email scope
* should result in browser session with OP
* should result in RP session
* may result in OP<sub>3</sub> session

#### Simple Registration User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign-in via third party provider
     And I authenticate with the third party provider
     And I consent to authorize the OP
    Then I should be redirected to the RP
     And I should be authenticated


#### Authorization Code Flow Example

1. User arrives at OP /authorize endpoint by User-Agent request or redirect

        GET /authorize?
          response_type=code
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj
          &provider=THIRD.PARTY.PROVIDER.IDENTIFIER HTTP/1.1
        Host: server.example.com 
        
        NOTE: We could employ an optional "provider" parameter to indicate 
              the third party provider a user wishes to sign in with. Then we skip 
              step 2. 

2. OP validates parameters and optionally redirects to /signin endpoint 

        GET /signin?target=BASE64URL_ENCODED_AUTH_REQUEST HTTP/1.1
        Host: server.example.com 

3. OP initiates authentication via third party provider

        // AUTH REQ SPECIFICS DEPEND ON PROVIDER REQUIREMENTS
        // SHOULD USE AUTHORIZATION CODE FLOW WHERE POSSIBLE

4. Third party provider issues authorization code and redirects to OP callback endpoint

        HTTP/1.1 302 Found
        Location: https://server.example.com/cb?
          code=SplxlOBeZQQYbYS6WxSbIA
          &state=af0ifjsldkj

5. OP requests security tokens from third party provider

        POST /token HTTP/1.1
        Host: accounts.google.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
        grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
          &redirect_uri=https%3A%2F%server.example.com%2Fcb

6. OP verifies security tokens

7. OP requests profile from third party provider (userinfo)

        GET /userinfo HTTP/1.1
        Host: accounts.google.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Bearer THIRD.PARTY.ACCESS.TOKEN

8. OP creates user account and stores third party security tokens

9. OP issues Authorization Code

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb?
          code=YbYS6WxSbIASplxlOBeZQQ
          &state=af0ifjsldkj

10. RP requests security tokens

        POST /token HTTP/1.1
        Host: server.example.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Bearer SELF.ISSUED.SIGNED.JWT
        grant_type=authorization_code&code=YbYS6WxSbIASplxlOBeZQQ
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb


11. OP issues security tokens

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

          // NOTE: We can pass along third party access tokens in this response.


12. RP establishes client-local session


#### Implicit Flow Example

1. User arrives at OP /authorize endpoint by User-Agent request or redirect

        GET /authorize?
          response_type=id_token%20token
          &client_id=s6BhdRkqt3
          &redirect_uri=https%3A%2F%2Fclient.example.org%2Fcb
          &scope=openid%20profile
          &state=af0ifjsldkj
          &nonce=n-0S6_WzA2Mj
          &provider=THIRD.PARTY.PROVIDER.IDENTIFIER HTTP/1.1
        Host: server.example.com 
        
        NOTE: We could employ an optional "provider" parameter to indicate 
              the third party provider a user wishes to sign in with. Then we skip 
              step 2. 

2. OP validates parameters and optionally redirects to /signin endpoint 

        GET /signin?target=BASE64URL_ENCODED_AUTH_REQUEST HTTP/1.1
        Host: server.example.com 

3. OP initiates authentication via third party provider

        // AUTH REQ SPECIFICS DEPEND ON PROVIDER REQUIREMENTS
        // SHOULD USE AUTHORIZATION CODE FLOW WHERE POSSIBLE

4. Third party provider issues authorization code and redirects to OP callback endpoint

        HTTP/1.1 302 Found
        Location: https://server.example.com/cb?
          code=SplxlOBeZQQYbYS6WxSbIA
          &state=af0ifjsldkj

5. OP requests security tokens from third party provider

        POST /token HTTP/1.1
        Host: accounts.google.com
        Content-Type: application/x-www-form-urlencoded
        Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
        grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
          &redirect_uri=https%3A%2F%server.example.com%2Fcb

6. OP verifies security tokens

7. OP creates user account and stores third party security tokens

8. OP issues security tokens and redirects to RP

        HTTP/1.1 302 Found
        Location: https://client.example.org/cb#
          access_token=SlAV32hkKG
          &token_type=bearer
          &id_token=eyJ0 ... NiJ9.eyJ1c ... I6IjIifX0.DeWt4Qu ... ZXso
          &expires_in=3600
          &state=af0ifjsldkj

9. RP establishes client-local session



#### Hybrid Flow Example
