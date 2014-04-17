Anvil Connect supports a variety of authentication and authorization scenarios via OpenID Connect and OAuth 2.0. 

### Authorization Server Configuration

* [[Installation]]
* [[Generating server credentials (key pair)]]
* [[Creating administrative credentials (user account)]]
* [[Configuring Server Options]]

### Simple Authentication and Authorization

Applications within the same security realm as an authorization server (trusted clients) authenticate and obtain security tokens according to the flows specified by OpenID Connect. With trusted clients, however, it is not necessary to prompt the user for explicit authorization. Scope is predetermined during client configuration, and because of the trust relationship between the client and authorization server, user consent is implied. By default, access token scope is limited to the user's profile and email. Additional scope may be configured for the client in order to access other protected resources. With Simple Authentication and Authorization, the client maintains its own session via cookies or localStorage.

Registration of trusted clients requires privileged credentials.

* [[Trusted Client Registration]]
* [[Simple Password Registration]]
* [[Simple Password Authentication]]
* [[Simple Third Party Provider Registration]]
* [[Simple Third Party Provider Authentication]]
* [[Sign-in to Existing User Account with Different Provider]]
* [[Authorize User Account with Additional Providers]]
* [[Sign-in with Existing OP Session]]
* [[Refreshing Expired Tokens]]

### Third Party Authorization

Applications outside the security realm of the authorization server (third party clients) can also be registered. Third party clients authenticate and obtain authorization in the same way as trusted clients, however, these scenarios require the user's explicit consent as part of the authorization flow. Third party clients maintain their own sessions via cookies or localStorage.

* [[Third Party Client Registration]]
* [[Password Authentication with Authorization Initiated by Third Party Client]]
* ~~[[Third Party Provider Authentication with Authorization Initiated by Third Party Client]]~~
* ~~[[Third Party Provider Authorization with Existing User Initiated by Third Party Client]]~~

### Single Sign-On

Anvil Connect supports [[Single Sign-On]] via [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html). To deliver a SSO experience, clients rely on the user's session with the authorization server instead of maintaining their own.
