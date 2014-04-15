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


---

#### Implicit Flow Example


---

#### Hybrid Flow Example