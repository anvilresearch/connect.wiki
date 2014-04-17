#### Existing Session User Story

    Given I am an anonymous user
     And I visit a RP
     And I have an existing session at the OP
    When I choose to sign in
    Then I should be redirected to the RP
     And I should be authenticated

#### QUESTIONS

* How is this scenario affected by eliminating server sessions and pushing them to the browser?
  * Does the signin page check it's session and redirect to the authorization endpoint?
  * Does the authorization endpoint reissue tokens?