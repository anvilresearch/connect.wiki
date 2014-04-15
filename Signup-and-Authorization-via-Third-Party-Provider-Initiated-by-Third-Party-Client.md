#### Requirements

* should provision a user account based on the provider's user profile
* should store third party tokens with the new account
* should issue security tokens
* should result in browser session with OP
* may result in third party provider session
* should result in a third party client session

#### User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign in via a third party provider
     And I am authenticated with the third party
     And I consent to authorize the OP
    Then I should be redirected to the OP
     And I should be redirected to the RP
     And I should be authenticated

#### Authorization Code Flow Example

1. User arrives at OP `/authorize` endpoint by User-Agent request or redirect
2. OP validates parameters and initiates authentication via third party provider
3. ...
4. Third party provider redirects to ...

...
6. OP redirects to GET `/authorize` endpoint (with original query)
7. User submits consent
8. OP issues Authorization Code
9. RP<sub>3</sub> requests ID/Access Tokens from `/token` endpoint
10. OP issues ID Token (and Access Token?)
11. RP<sub>3</sub> establishes session independent of OP. 
---

#### Implicit Flow Example


---

#### Hybrid Flow Example