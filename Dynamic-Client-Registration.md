### Client Registration Endpoint

#### Registration Request

    POST /register HTTP/1.1
    Content-Type: application/json
    Accept: application/json
    Host: your.authorization.server

    {
      "client_name":"YOUR APP",
      "redirect_uris":["https://example.com/callback"]
    }

#### Registration Response
    
    HTTP/1.1 201 Created            
    cache-control: no-store
    pragma: no-cache
    content-type: application/json
    
    {
      "client_id":"e090a523-2ea8-43c8-b012b58ae60ce25d",
      "client_name":"Example",
      "application_type":"web",
      "redirect_uris":["https://example.com/callback"],
      "client_id_issued_at":1398534329550,
      "registration_client_uri":"https://accounts.anvil.io/register/e090a523-2ea8-43c8-b012-b58ae60ce25d",
      "registration_access_token":"eyJhbGciOiJSUzI1NiJ9.eyJ***2fQ.UmN***kE0"
    }

### Client Configuration Endpoint

#### Client Read Request

    GET /register/CLIENT_ID HTTP/1.1                                                                                                    
    Host: your.authorization.server
    Authorization: Bearer eyJ***iJ9.eyJ***2fQ.UmN***BsQ

#### Client Read Response

    HTTP/1.1 200 OK               
    content-type: application/json

    {
      "client_id":"e090a523-2ea8-43c8-b012-b58ae60ce25d",
      "client_name":"Example",
      "application_type":"web",
      "redirect_uris":["https://example.com/callback"],
      "client_id_issued_at":1398534329550,
      "registration_client_uri":"https://accounts.anvil.io/register/e090a523-2ea8-43c8-b012-b58ae60ce25d"
    }


#### Client Update Request

    PATCH /register/e090a523-2ea8-43c8-b012-b58ae60ce25d HTTP/1.1
    Host: your.authorization.server
    Authorization: Bearer eyJ***iJ9.eyJ***2fQ.UmN***0xR
    Content-type: application/json

    {
      "client_name":"UPDATED EXAMPLE"
    }

#### Client Update Response

    HTTP/1.1 200 OK
    content-type: application/json

    {
      "client_id":"e090a523-2ea8-43c8-b012-b58ae60ce25d",
      "client_name":"UPDATED EXAMPLE",
      "application_type":"web",
      "redirect_uris":["https://example.com/callback"],
      "client_id_issued_at":1398534329550,
      "registration_client_uri":"https://accounts.anvil.io/register/e090a523-2ea8-43c8-b012-b58ae60ce25d"
    }