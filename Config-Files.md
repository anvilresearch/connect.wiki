### Environments

Config files are named according to the NODE_ENV the server will run with. For <code>development</code>, the file should be named <code>config.development.json</code>. For <code>production</code>, the file should be named <code>config.production.json</code>.

### Database

### Providers

### Logging

### All Parameters

<dl>

<dt>issuer</dt>
<dd>REQUIRED – fully qualified base uri of the authorization server; e.g., <code>https://accounts.anvil.io</code></dd>

<dt>redis</dt>
<dd>REQUIRED – An object containing Redis server <code>url</code> and <code>auth</code> parameters.</dd>

<dt>client_registration</dt>
<dd>OPTIONAL – type of client registration permitted by the server. This parameter can be set to <code>dynamic</code>, <code>token</code>, or <code>scoped</code>. It defaults to <code>scoped</code>.

<dt>trusted_registration_scope</dt>
<dd>OPTIONAL – scope required to register a trusted client (defaults to <code>realm</code>)</dd>

<dt>providers</dt>
<dd>OPTIONAL – An object containing configuration for signing in via third party providers.</dd>

<dt>port</dt>
<dd>OPTIONAL – An integer value representing the port the server will be bound, unless a <code>PORT</code> environment variable is provided. Defaults to <code>3000</code>.</dd>

<dt>response_types_supported</dt>
<dd>OPTIONAL – An array listing the OAuth 2.0 <code>response_type</code> values the server should support. Defaults to <code>["code", "id_token token"]</code></dd>

<dt>grant_types_supported</dt>
<dd>OPTIONAL – An array listing the OAuth 2.0 <code>grant_type</code> values the server should support. Defaults to <code>["authorization_code", "refresh_token"]</code></dd>

<dt>subject_types_supported</dt>
<dd>OPTIONAL – An array listing the Subject Identifier types the server should support. Defaults to <code>["public"]</code></dd>

<dt>id_token_signing_alg_values_supported</dt>
<dd>OPTIONAL – An array listing the JWS signing algorithms the server should support. Defaults to <code>["RS256"]</code></dd>

<dt>token_endpoint_auth_methods_supported</dt>
<dd>OPTIONAL – An array listing Client Authentication methods supported by the token endpoint. Defaults to <code>["client_secret_basic", "client_secret_post"]</code></dd>

<dt>claim_types_supported</dt>
<dd>OPTIONAL – An array listing Claim Types the server should support. Defaults to <code>["normal"]</code>.</dd>

<dt>claims_supported</dt>
<dd>OPTIONAL – An array listing Claim Names of the claims the server may be able to provide values for. Defaults to <code>["iss", "sub", "aud", "acr", "name", "given_name", "family_name", "middle_name", "nickname", "preferred_username", "profile", "picture", "website", "email", "email_verified", "zoneinfo", "locale", "joined_at", "updated_at"]</code></dd>

<dt>service_documentation</dt>
<dd>OPTIONAL – URL of developer documentation for this server. Defaults to <code>https://github.com/christiansmith/anvil-connect/wiki</code></dd>

<dt></dt>
<dd></dd>

<dt></dt>
<dd></dd>

<dt></dt>
<dd></dd>

<dt></dt>
<dd></dd>

<dt></dt>
<dd></dd>

<dt></dt>
<dd></dd>
</dl>



#### Example

    {
      "issuer": "https://accounts.anvil.io",
      "client_registration": "dynamic",
      "providers": {
        "google": {
          "clientID": "<CLIENT_ID>",
          "clientSecret": "<CLIENT_SECRET>",
          "callbackURL": "https://accounts.anvil.io/connect/google/callback",
          "passReqToCallback": true,
          "scope": [
            "https://www.googleapis.com/auth/userinfo.profile",
            "https://www.googleapis.com/auth/userinfo.email"
          ]
        }
      },
      "redis": {
        "url": "redis://HOST:PORT",
        "auth": "PASSWORD"
      }
    }