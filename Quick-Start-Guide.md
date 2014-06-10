# Initial development

0. Install CLI

       `$ npm install -g anvil-connect`

1. Generate a deployment repository

       `$ nv init deployment`

2. Install npm dependencies

       `$ npm install`

3. Configure environments (optional)

       `{}`

4. Initialize development database

       `$ nv init db`

5. Create a privileged user

       ```
       $ open <authorization-uri>
       $ nv assign <email> authority
       ```

6. Run the server

       `$ node server.js`

7. Customize the server


# Deploy to Modulus.io

1. Complete development steps
2. Create a project on modulus
3. Set key pair environment variables. Copy `keys/private.pem` to the `ANVIL_CONNECT_PRIVATE_KEY` environment variable. Copy `keys/public.pem` to the `ANVIL_CONNECT_PUBLIC_KEY` variable.

   ```bash
   $ nv copy keys/private.pem
   $ nv copy keys/public.pem
   ```

4. Configure production environment

       `{}`

5. Deploy

       `$ modulus deploy`



