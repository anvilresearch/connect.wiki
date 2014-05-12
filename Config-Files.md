### Parameters

<dl>

<dt>issuer</dt>
<dd>fully qualified base uri of the authorization server; e.g., <code>https://accounts.anvil.io</code></dd>

<dt>client_registration</dt>
<dd>type of client registration permitted by the server. This parameter can be set to <code>dynamic</code>, <code>token</code>, or <code>scoped</code>. It defaults to <code>scoped</code>.

<dt>trusted_registration_scope</dt>
<dd>scope required to register a trusted client.</dd>

<dt>providers</dt>
<dd>object containing configuration for signing in via third party providers.</dd>

<dt>keypair</dt>
<dd>object containing paths to the server's <code>public</code> and <code>private</code> keys</dd>

<dt>redis</dt>
<dd>object containing Redis server <code>url</code> and <code>auth</code> parameters.</dd>

</dl>

### Environments

#### config.development.json

#### config.production.json