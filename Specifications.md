### Simple Authentication

These cases involve trusted clients and do not require the authorization step. User consent and scope are predetermined and implied.

* [[Authentication via Third Party Provider Initiated by Third Party Client (server)]]
* [[Authentication via Third Party Provider Initiated by Third Party Client (browser)]]

### Third Party Authorization

These cases demonstrate OAuth-style authorization for third party API access with the addition of OpenID Connect's identity layer. This is not "single sign-on", as the relying parties maintain their own user sessions. Explicit consent is required.

* [[Password Signup and Authorization Initiated by Third Party Client]]
* [[Signup and Authorization via Third Party Provider Initiated by Third Party Client]]
* [[Federated Signup]]
* [[Federated Sign-in]]

### Single Sign-On

These cases demonstrate SAML/CAS-like single sign-on via [OpenID Connect Session Management](http://openid.net/specs/openid-connect-session-1_0.html), where the relying party polls the user's session state at the OP. Consent is predetermined and implied.

* [[Password Signup]]
* [[Password Sign-in]]
* [[Federated Signup]]
* [[Federated Sign-in]]