Anvil Connect supports a variety of authentication and authorization scenarios via OpenID Connect and OAuth 2.0. 

### Simple Authentication and Authorization

Applications within the same security realm as an authorization server (trusted clients) authenticate and obtain security tokens according to the flows defined by OpenID Connect. With trusted clients, however, it is not necessary to prompt the user for explicit authorization. 

Scope is predetermined during client configuration, and because of the trust relationship between the client and authorization server, user consent is implied. By default, access token scope is limited to the user's profile and email. Additional scope may be configured for the client in order to access other protected resources.

With Simple Authentication and Authorization, the client maintains its own session via cookies or localStorage.

* [[Simple Password Registration]]
* [[Simple Password Authentication]]
* [[Simple Third Party Provider Registration]]
* [[Simple Third Party Provider Authentication]]


### Third Party Authorization

Anvil Connect can be used to provide third parties with API access. These scenarios require the user's explicit consent as part of the authorization flow. The relying party maintains its own user session.

* [[Password Authentication with Authorization Initiated by Third Party Client]]
* [[Third Party Provider Authentication with Authorization Initiated by Third Party Client]]
* [[Third Party Provider Authorization with Existing User Initiated by Third Party Client]]

### Single Sign-On

Anvil Connect supports [[Single Sign-On]] via [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html). 
