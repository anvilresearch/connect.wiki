### Parameters

<dl>

<dt>issuer</dt>
<dd>fully qualified base uri of the authorization server; e.g., <code>https://accounts.anvil.io</code></dd>

<dt>client_registration</dt>
<dd>type of client registration permitted by the server. This parameter can be set to <code>dynamic</code>, <code>token</code>, or <code>scoped</code>. It defaults to <code>scoped</code>.

<dt>trusted_registration_scope</dt>
<dd>scope required to register a trusted client (defaults to <code>realm</code>)</dd>

<dt>providers</dt>
<dd>object containing configuration for signing in via third party providers.</dd>

<dt>keypair</dt>
<dd>object containing paths to the server's <code>public</code> and <code>private</code> keys</dd>

<dt>redis</dt>
<dd>object containing Redis server <code>url</code> and <code>auth</code> parameters.</dd>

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
      "keypair": {
        "private": "./path/to/keys/private.pem",
        "public": "./path/to/keys/public.pem"
      },
      "redis": {
        "url": "redis://HOST:PORT",
        "auth": "PASSWORD"
      }
    }