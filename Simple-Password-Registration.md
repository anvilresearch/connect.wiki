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
0. OPTIONAL Navigate to authorize endpoint (and redirect to signin if unauthenticated)
1. Navigate or redirect to the signup view with an encoded target parameter
2. Post email and password credentials to signup endpoint
3. Redirect to authorize endpoint
4. Issue authorization code
5. Request security tokens
6. Issue tokens and redirect to client

#### Implicit Flow Example

0. Register trusted client
0. OPTIONAL Navigate to authorize endpoint (and redirect to signin if unauthenticated)
1. Navigate or redirect to the signup view with an encoded target parameter
2. Post email and password credentials to signup endpoint
3. Redirect to authorize endpoint
4. Issue tokens and redirect to client

#### Hybrid Flow Example


