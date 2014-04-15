### Simple Authentication

Using Anvil Connect, trusted clients (i.e., applications within the same security realm as the authorization server) can authenticate by obtaining an ID Token and establishing their own session. They do not require explicit user authorization. Scope is predetermined during client registration. User consent is implied. These examples apply when access to protected resources outside the scope of the client is not required.

* [[Simple Password Registration]]
* [[Simple Password Authentication]]
* [[Simple Third Party Provider Registration]]
* [[Simple Third Party Provider Authentication]]

### Simple Authentication with Authorization

In addition to authenticating with ID Tokens, trusted clients may require access to protected resources on other systems within the same security realm as the authorization server. In this case, the requirements are the same as for Simple Authentication, with additional prescribed and issued scopes as required by the client.

### Third Party Authorization

Anvil Connect can be used to provide third parties with API access. These scenarios require the user's explicit consent as part of the authorization flow. The relying party maintains its own user session.

* [[Password Authentication with Authorization Initiated by Third Party Client]]
* [[Third Party Provider Authentication with Authorization Initiated by Third Party Client]]


### Single Sign-On

SAML/CAS-like single sign-on via [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html), where the relying party polls the user's session state at the OP. Consent is predetermined and implied.

* [[Password SSO]]
* [[Third Party Provider SSO]]