### Simple Authentication

These cases involve trusted clients and do not require the authorization step. User consent and scope are predetermined and implied.

* [[Password Authentication Initiated by Trusted Client]]
* [[Third Party Provider Authentication Initiated by Trusted Client]]

### Third Party Authorization

These cases demonstrate OAuth-style authorization for third party API access with the addition of OpenID Connect's identity layer. This is not "single sign-on", as the relying parties maintain their own user sessions. Explicit consent is required.

* [[Password Authentication with Authorization Initiated by Third Party Client]]
* [[Third Party Provider Authentication with Authorization Initiated by Third Party Client]]


### Single Sign-On

These cases demonstrate SAML/CAS-like single sign-on via [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html), where the relying party polls the user's session state at the OP. Consent is predetermined and implied.

* [[Password Signup]]
* [[Password Sign-in]]
* [[Federated Signup]]
* [[Federated Sign-in]]