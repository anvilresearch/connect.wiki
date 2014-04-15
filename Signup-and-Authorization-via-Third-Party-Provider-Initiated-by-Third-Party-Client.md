#### Requirements

* should provision a user account based on the provider's user profile
* should store third party tokens with the new account
* should issue security tokens
* should result in browser session with OP
* may result in third party provider session
* should result in a third party client session

#### Views

* `/signup`
* `/signin`
* `/authorize`

#### Endpoints

* `/authorize`
* `/token`
* `/callback`
* `/userinfo`

#### User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign in via a third party provider
     And I am authenticated with the third party
     And I consent to authorize the OP
    Then I should be redirected to the OP
    When I consent to authorize the RP
    Then I should be redirected to the RP
     And I should be authenticated

#### Authorization Code Flow Example

1. User arrives at OP `/authorize` endpoint by User-Agent request or redirect
2. OP validates parameters and initiates authentication via third party provider
3. Third party provider issues authorization code and redirects to OP callback endpoint
4. OP requests security tokens from third party provider
5. OP verifies security tokens
6. OP creates user account and stores third party security tokens
7. OP issues Authorization Code
8. RP<sub>3</sub> requests ID/Access Tokens from `/token` endpoint
9. OP issues ID Token (and Access Token?)
10. RP<sub>3</sub> establishes session independent of OP. 

---

#### Implicit Flow Example


---

#### Hybrid Flow Example