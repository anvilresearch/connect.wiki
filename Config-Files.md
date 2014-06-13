### Parameters

<dl>

<dt>issuer</dt>
<dd>REQUIRED – fully qualified base uri of the authorization server; e.g., <code>https://accounts.anvil.io</code></dd>

<dt>client_registration</dt>
<dd>type of client registration permitted by the server. This parameter can be set to <code>dynamic</code>, <code>token</code>, or <code>scoped</code>. It defaults to <code>scoped</code>.

<dt>trusted_registration_scope</dt>
<dd>scope required to register a trusted client (defaults to <code>realm</code>)</dd>

<dt>providers</dt>
<dd>OPTIONAL – An object containing configuration for signing in via third party providers.</dd>

<dt>port</dt>
<dd>OPTIONAL – An integer value representing the port the server will be bound, unless a `PORT` environment variable is provided. Defaults to `3000`.</dd>

<dt>redis</dt>
<dd>REQUIRED – An object containing Redis server <code>url</code> and <code>auth</code> parameters.</dd>

<dt>response_types_supported</dt>
<dd>OPTIONAL – An array listing the OAuth 2.0 `response_type` values the server should support. Defaults to `["code", "id_token token"]`</dd>

<dt>grant_types_supported</dt>
<dd>OPTIONAL – An array listing the OAuth 2.0 `grant_type` values the server should support. Defaults to `["authorization_code", "refresh_token"]`</dd>

<dt>subject_types_supported</dt>
<dd>OPTIONAL – An array listing the Subject Identifier types the server should support. Defaults to `["public"]`</dd>

<dt>id_token_signing_alg_values_supported</dt>
<dd>OPTIONAL – An array listing the JWS signing algorithms the server should support. Defaults to `["RS256"]`</dd>

<dt>token_endpoint_auth_methods_supported</dt>
<dd>OPTIONAL – An array listing Client Authentication methods supported by the token endpoint. Defaults to `["client_secret_basic", "client_secret_post"]`</dd>

<dt>claim_types_supported</dt>
<dd>OPTIONAL – An array listing Claim Types the server should support. Defaults to `["normal"]`.</dd>

<dt>claims_supported</dt>
<dd>OPTIONAL – An array listing Claim Names of the claims the server may be able to provide values for. Defaults to `["iss", "sub", "aud", "acr", "name", "given_name", "family_name", "middle_name", "nickname", "preferred_username", "profile", "picture", "website", "email", "email_verified", "zoneinfo", "locale", "joined_at", "updated_at"]`</dd>

<dt>service_documentation</dt>
<dd>URL of developer documentation for this server. Defaults to `https://github.com/christiansmith/anvil-connect/wiki`</dd>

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

### Environments

Config files are named according to the NODE_ENV the server will run with. For <code>development</code>, the file should be named <code>config.development.json</code>. For <code>production</code>, the file should be named <code>config.production.json</code>.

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