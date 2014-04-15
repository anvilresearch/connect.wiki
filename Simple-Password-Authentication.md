#### Requirements

##### Anvil Connect Simple Authentication:

* should require RP to be within the security realm of the authorization server
* should require RP to have prescribed scope of `openid`, `profile`, and `email`
* should require RP to have permission to assume consent
* should allow RP to be registered as `public` or `confidential` client type
* should require a known email
* should require a matching password
* should issue ID Token
* should issue Access Token with openid, profile, and email scope
* should result in browser session with OP
* should result in RP session

##### Anvil Connect Simple User Registration:

* should provision a user account based on form submission
* should hash the user's password
* should authenticate the user


#### Signup User Story

    Given I am an anonymous user
     And I visit a RP
     And I have not yet registered
    When I choose to sign up
     And I submit valid email and password credentials
    Then I should be redirected to the RP
     And I should be authenticated

#### Sign-in User Story

    Given I am an anonymous user
     And I visit a RP
     And I have previously registered
    When I choose to sign in
     And I submit valid email and password credentials
    Then I should be redirected to the RP
     And I should be authenticated

#### Authorization Code Flow Example



#### Implicit Flow Example



#### Hybrid Flow Example



