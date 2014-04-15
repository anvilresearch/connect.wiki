#### Requirements

##### Anvil Connect Simple Third-Party Authentication:

* should require RP to be within the security realm of the authorization server
* should require RP to have prescribed scope of `openid`, `profile`, and `email`
* should require RP to have permission to assume consent
* should allow RP to be registered as `public` or `confidential` client type
* should update a user account based on the user's third party provider profile
* should update security tokens issued by the third party provider
* should issue ID Token
* should issue Access Token with openid, profile, and email scope
* should result in browser session with OP
* should result in RP session
* may result in OP<sub>3</sub> session

#### Simple Authentication User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign-in via third party provider
     And I authenticate with the third party provider
    Then I should be redirected to the RP
     And I should be authenticated


#### Authorization Code Flow Example



#### Implicit Flow Example



#### Hybrid Flow Example
