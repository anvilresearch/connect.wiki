### Install

```bash
$ npm install -g anvil-connect
```

### Generate Deployment Respository

Run the following command in an empty directory.

```bash
$ nv init deployment
```

This will create a deployment repository that looks something like this:

```
├── .git
├── .gitignore
├── .modulusignore
├── config.development.json
├── config.production.json
├── keys
│   ├── private.pem
│   └── public.pem
├── package.json
├── public
├── server.js
└── views
    ├── authorize.jade
    ├── signin.jade
    └── signup.jade
```

Anvil Connect aims to be easily customizable. Using a deployment repository allows you to serve your own static assets, customize views (HTML templates), manage dependencies and keep your configuration under version control.

### Configure

* [[Config Files]]
* [[Initialize Database]]
* [[Client Registration Settings]]
* [[User Roles and Scope]]
* [[Assigning User Roles]]
* [[Logging]]

### Customize

### CLI



### HTTP API

* [[Discovery]]
* [[Dynamic Client Registration]]
* Authentication and Authorization
  * [[Authorization Code Flow]]
  * [[Implicit Flow]]
  * [[Hybrid Flow]]
  * [[Refreshing Tokens]]
* [[UserInfo]]
* [[Access Token Verification]]

### Client Libraries

* Node.js
  * [Passport OpenID Connect](https://github.com/jaredhanson/passport-openidconnect) | [Example](https://gist.github.com/christiansmith/7f5a9e5ed24750233e1e)
  * [Anvil Connect Nodejs](https://github.com/christiansmith/anvil-connect-nodejs)

### Contribute

* [[Developing]]