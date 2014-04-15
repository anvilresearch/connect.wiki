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



#### Implicit Flow Example



#### Hybrid Flow Example

