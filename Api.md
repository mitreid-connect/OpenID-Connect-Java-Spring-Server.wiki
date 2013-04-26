The MITREid Connect server has a robust RESTful API that is used to manage various aspects of the server's configuration. In fact, the administration UI is really just a JavaScript application that uses this RESTful API to do its job.

The API may be accessed through an active web session within the application (ie, any JavaScript running on the server itself) or through authorizing a client application through OAuth.

## Clients

Manages all registered clients on the system, both statically and dynamically registered. Note that in this API's data model, the **id** field is distinct from the **clientId** field used in OAuth. This is a deliberate distinction to allow the **clientId** to be edited through the API.

Endpoint: **`/api/clients`**

### GET /api/clients

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get a list of all clients on the system, returns results in `application/json`.

```
[
    {
        "id": 1,
        "clientId": "client",
        "clientSecret": "secret",
        "redirectUris": [
            "http://localhost/",
            "http://localhost:8080/"
        ],
        "clientName": "Test Client",
        "clientUri": null,
        "logoUri": null,
        "contacts": [ ],
        "tosUri": null,
        "tokenEndpointAuthMethod": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "grantTypes": [
            "implicit",
            "authorization_code",
            "urn:ietf:params:oauth:grant_type:redelegate",
            "refresh_token"
        ],
        "responseTypes": [ ],
        "policyUri": null,
        "jwksUri": null,
        "applicationType": null,
        "sectorIdentifierUri": null,
        "subjectType": null,
        "requestObjectSigningAlg": null,
        "userInfoSignedResponseAlg": null,
        "userInfoEncryptedResponseAlg": null,
        "userInfoEncryptedResponseEnc": null,
        "idTokenSignedResponseAlg": null,
        "idTokenEncryptedResponseAlg": null,
        "idTokenEncryptedResponseEnc": null,
        "defaultMaxAge": null,
        "requireAuthTime": null,
        "defaultACRvalues": [ ],
        "initiateLoginUri": null,
        "postLogoutRedirectUri": null,
        "requestUris": [ ],
        "authorities": [ ],
        "accessTokenValiditySeconds": 3600,
        "refreshTokenValiditySeconds": null,
        "resourceIds": [ ],
        "clientDescription": null,
        "reuseRefreshToken": true,
        "dynamicallyRegistered": false,
        "allowIntrospection": true,
        "idTokenValiditySeconds": 600,
        "createdAt": null
    }
]
```
*Note:* This method will return different information depending on whether or not the authorized user is an administrator. A non-administrator will get a limited set of information back:

```
[
    {
        "id": 1,
        "clientId": "client",
        "clientName": "Test Client",
        "logoUri": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "clientDescription": null
    }
]
```

### POST /api/clients

_Requires **ROLE_ADMIN** access._

Create a new client on the system. Message body is an `application/json` object with all client parameters:

```
{
        "clientId": "client",
        "clientSecret": "secret",
        "redirectUris": [
            "http://localhost/",
            "http://localhost:8080/"
        ],
        "clientName": "Test Client",
        "clientUri": null,
        "logoUri": null,
        "contacts": [ ],
        "tosUri": null,
        "tokenEndpointAuthMethod": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "grantTypes": [
            "implicit",
            "authorization_code",
            "urn:ietf:params:oauth:grant_type:redelegate",
            "refresh_token"
        ],
        "responseTypes": [ ],
        "policyUri": null,
        "jwksUri": null,
        "applicationType": null,
        "sectorIdentifierUri": null,
        "subjectType": null,
        "requestObjectSigningAlg": null,
        "userInfoSignedResponseAlg": null,
        "userInfoEncryptedResponseAlg": null,
        "userInfoEncryptedResponseEnc": null,
        "idTokenSignedResponseAlg": null,
        "idTokenEncryptedResponseAlg": null,
        "idTokenEncryptedResponseEnc": null,
        "defaultMaxAge": null,
        "requireAuthTime": null,
        "defaultACRvalues": [ ],
        "initiateLoginUri": null,
        "postLogoutRedirectUri": null,
        "requestUris": [ ],
        "authorities": [ ],
        "accessTokenValiditySeconds": 3600,
        "refreshTokenValiditySeconds": null,
        "resourceIds": [ ],
        "clientDescription": null,
        "reuseRefreshToken": true,
        "dynamicallyRegistered": false,
        "allowIntrospection": true,
        "idTokenValiditySeconds": 600,
        "createdAt": null
}
```

Any omitted values will be filled in with appropriate defaults in the following manner:

- If `clientId` is empty, a new client id will be generated by the server
- If `clientSecret` is empty and a field named `generateSecret` is sent and set to `true`, then a new client secret will be generated by the server
- If `scope` is omitted or null, all system scopes marked as "default" will be assigned to the client

The server will return an updated copy of the object in `application/json` format as described under **GET /api/clients/{id}**.

### GET /api/clients/{id}

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get information about a specific client identified by {id} in the url, in `application/json` format. 

For example, the call to `/api/clients/1` would return:

```
{
        "id": 1,
        "clientId": "client",
        "clientSecret": "secret",
        "redirectUris": [
            "http://localhost/",
            "http://localhost:8080/"
        ],
        "clientName": "Test Client",
        "clientUri": null,
        "logoUri": null,
        "contacts": [ ],
        "tosUri": null,
        "tokenEndpointAuthMethod": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "grantTypes": [
            "implicit",
            "authorization_code",
            "urn:ietf:params:oauth:grant_type:redelegate",
            "refresh_token"
        ],
        "responseTypes": [ ],
        "policyUri": null,
        "jwksUri": null,
        "applicationType": null,
        "sectorIdentifierUri": null,
        "subjectType": null,
        "requestObjectSigningAlg": null,
        "userInfoSignedResponseAlg": null,
        "userInfoEncryptedResponseAlg": null,
        "userInfoEncryptedResponseEnc": null,
        "idTokenSignedResponseAlg": null,
        "idTokenEncryptedResponseAlg": null,
        "idTokenEncryptedResponseEnc": null,
        "defaultMaxAge": null,
        "requireAuthTime": null,
        "defaultACRvalues": [ ],
        "initiateLoginUri": null,
        "postLogoutRedirectUri": null,
        "requestUris": [ ],
        "authorities": [ ],
        "accessTokenValiditySeconds": 3600,
        "refreshTokenValiditySeconds": null,
        "resourceIds": [ ],
        "clientDescription": null,
        "reuseRefreshToken": true,
        "dynamicallyRegistered": false,
        "allowIntrospection": true,
        "idTokenValiditySeconds": 600,
        "createdAt": null
}
```
*Note:* This method will return different information depending on whether or not the authorized user is an administrator. A non-administrator will get a limited set of information back:

```
{
        "id": 1,
        "clientId": "client",
        "clientName": "Test Client",
        "logoUri": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "clientDescription": null
}
```

### PUT /api/clients/{id}

_Requires **ROLE_ADMIN** access._

Update the information for the client identified by {id} in the URL. The request body must be `application/json` describing the entire client object:

```
{
        "id": 1,
        "clientId": "client",
        "clientSecret": "secret",
        "redirectUris": [
            "http://localhost/",
            "http://localhost:8080/"
        ],
        "clientName": "Test Client",
        "clientUri": null,
        "logoUri": null,
        "contacts": [ ],
        "tosUri": null,
        "tokenEndpointAuthMethod": null,
        "scope": [
            "phone",
            "openid",
            "offline_access",
            "address",
            "email",
            "profile"
        ],
        "grantTypes": [
            "implicit",
            "authorization_code",
            "urn:ietf:params:oauth:grant_type:redelegate",
            "refresh_token"
        ],
        "responseTypes": [ ],
        "policyUri": null,
        "jwksUri": null,
        "applicationType": null,
        "sectorIdentifierUri": null,
        "subjectType": null,
        "requestObjectSigningAlg": null,
        "userInfoSignedResponseAlg": null,
        "userInfoEncryptedResponseAlg": null,
        "userInfoEncryptedResponseEnc": null,
        "idTokenSignedResponseAlg": null,
        "idTokenEncryptedResponseAlg": null,
        "idTokenEncryptedResponseEnc": null,
        "defaultMaxAge": null,
        "requireAuthTime": null,
        "defaultACRvalues": [ ],
        "initiateLoginUri": null,
        "postLogoutRedirectUri": null,
        "requestUris": [ ],
        "authorities": [ ],
        "accessTokenValiditySeconds": 3600,
        "refreshTokenValiditySeconds": null,
        "resourceIds": [ ],
        "clientDescription": null,
        "reuseRefreshToken": true,
        "dynamicallyRegistered": false,
        "allowIntrospection": true,
        "idTokenValiditySeconds": 600,
        "createdAt": null
}
```

Any omitted values will be filled in with appropriate defaults in the following manner:

- If `clientId` is empty, a new client id will be generated by the server
- If `clientSecret` is empty and a field named `generateSecret` is sent and set to `true`, then a new client secret will be generated by the server
- If `scope` is omitted or null, all system scopes marked as "default" will be assigned to the client

The server will return an updated copy of the object in `application/json` format as described under **GET /api/clients/{id}** on success.

### DELETE /api/clients/{id}

_Requires **ROLE_ADMIN** access._

Deletes the client with the {id} in the URL.

Returns HTTP 200 with an empty page on success.

## Whitelists

Whitelist entries allow an administrator to specify which clients will not cause a prompt a user for authorization under certain circumstances, such as a subset of the scopes for that client.

Endpoint: **`/api/whitelist`**

### GET /api/whitelist

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get a list of all whitelists on the system, returns results in `application/json`.

```
[
    {
        "id": 1,
        "creatorUserId": "jricher",
        "clientId": "client",
        "allowedScopes": [
            "email",
            "openid",
            "profile"
        ]
    }
]
```

### POST /api/whitelist

_Requires **ROLE_ADMIN** access._

Create a new whitelist on the system. Message body is an `application/json` object with all information:

```
{
        "creatorUserId": "jricher",
        "clientId": "client",
        "allowedScopes": [
            "email",
            "openid",
            "profile"
        ]
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/whitelist/{id}** on success.

### GET /api/whitelist/{id}

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get information about a specific whitelist identified by {id} in the url, in `application/json` format. 

For example, the call to `/api/whitelist/1` would return:

```
{
        "id": 1,
        "creatorUserId": "jricher",
        "clientId": "client",
        "allowedScopes": [
            "email",
            "openid",
            "profile"
        ]
}
```

### PUT /api/whitelist/{id}

_Requires **ROLE_ADMIN** access._

Update the information for the whitelist identified by {id} in the URL. The request body must be `application/json` describing the entire whitelist object:

```
{
        "id": 1,
        "creatorUserId": "jricher",
        "clientId": "client",
        "allowedScopes": [
            "email",
            "openid",
            "profile"
        ]
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/whitelist/{id}** on success.

### DELETE /api/whitelist/{id}

_Requires **ROLE_ADMIN** access._

Deletes the whitelist with the {id} in the URL.

Returns HTTP 200 with an empty page on success.


## Blacklists

Blacklist entries allow an administrator to determine which URLs may not be used as redirect URIs for any clients, either dynamically or statically registered.

Endpoint: **`/api/blacklist`**

### GET /api/blacklist

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get a list of all blacklists on the system, returns results in `application/json`.

```
[
    {
        "id": 1,
        "uri": "http://baddomain.com/"
    },
    {
        "id": 2,
        "uri": "http://evil.biz/"
    }
]
```

### POST /api/blacklist

_Requires **ROLE_ADMIN** access._

Create a new blacklist on the system. Message body is an `application/json` object with all information:

```
{
        "uri": "http://baddomain.com/"
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/blacklist/{id}** on success.

### GET /api/blacklist/{id}

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get information about a specific blacklist identified by {id} in the url, in `application/json` format. 

For example, the call to `/api/blacklist/1` would return:

```
{
        "uri": "http://baddomain.com/"
}
```

### PUT /api/blacklist/{id}

_Requires **ROLE_ADMIN** access._

Update the information for the blacklist identified by {id} in the URL. The request body must be `application/json` describing the entire blacklist object:

```
{
        "uri": "http://baddomain.com/"
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/blacklist/{id}** on success.

### DELETE /api/blacklist/{id}

_Requires **ROLE_ADMIN** access._

Deletes the blacklist with the {id} in the URL.

Returns HTTP 200 with an empty page on success.

## System Scopes

System scopes define special scopes that have metadata attached to them such as a human-redable description, an icon, and flags indicating whether or not they are assigned to newly-created clients (`defaultScope`) or are avilable for dynamically registered clients to request (`allowDynReg`). Clients that are managed through the admin UI/API can have scopes that are not registered as system scopes.

Endpoint: **`/api/scopes`**

### GET /api/scopes

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get a list of all system scopes on the system, returns results in `application/json`.

```
[
    {
        "id": 1,
        "value": "openid",
        "description": "log in using your identity",
        "icon": "user",
        "allowDynReg": true,
        "defaultScope": true
    },
    {
        "id": 2,
        "value": "profile",
        "description": "basic profile information",
        "icon": "list-alt",
        "allowDynReg": true,
        "defaultScope": true
    },
    {
        "id": 3,
        "value": "email",
        "description": "email address",
        "icon": "envelope",
        "allowDynReg": true,
        "defaultScope": true
    },
    {
        "id": 4,
        "value": "address",
        "description": "physical address",
        "icon": "home",
        "allowDynReg": true,
        "defaultScope": true
    },
    {
        "id": 5,
        "value": "phone",
        "description": "telephone number",
        "icon": "bell",
        "allowDynReg": true,
        "defaultScope": true
    },
    {
        "id": 6,
        "value": "offline_access",
        "description": "offline access",
        "icon": "time",
        "allowDynReg": true,
        "defaultScope": true
    }
]
```

### POST /api/scopes

_Requires **ROLE_ADMIN** access._

Create a new scope on the system. Message body is an `application/json` object with all information:

```
{
    "value": "openid",
    "description": "log in using your identity",
    "icon": "user",
    "allowDynReg": true,
    "defaultScope": true
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/scopes/{id}** on success. Scope values must be unique. If a client attempts to create a new scope with an existing value, the request will be rejected.

### GET /api/scopes/{id}

_Requires **ROLE_USER** or **ROLE_ADMIN** access._

Get information about a specific scope identified by {id} in the url, in `application/json` format. 

For example, the call to `/api/scope/1` would return:

```
{
    "id": 1,
    "value": "openid",
    "description": "log in using your identity",
    "icon": "user",
    "allowDynReg": true,
    "defaultScope": true
}
```

### PUT /api/blacklist/{id}

_Requires **ROLE_ADMIN** access._

Update the information for the scope identified by {id} in the URL. The request body must be `application/json` describing the entire scope object:

```
{
    "id": 1,
    "value": "openid",
    "description": "log in using your identity",
    "icon": "user",
    "allowDynReg": true,
    "defaultScope": true
}
```

The server will return an updated copy of the object in `application/json` format as described under **GET /api/scope/{id}** on success.

### DELETE /api/scope/{id}

_Requires **ROLE_ADMIN** access._

Deletes the scope with the {id} in the URL. Any clients that are currently registered with the scope will retain this scope value but will no longer have the user-readable text or icon associated with it.

Returns HTTP 200 with an empty page on success.

## User Site Approvals

Approved sites represent a decision by an end user (or "authorization grant") that has been stored. Future authorization requests that match the parameters of this approval will be granted automatically. This API allows for reading and deleting existing approvals. New approvals are created during the normal course of the OAuth protocol.

Endpoint: **`/api/approved`**

### GET /api/approved

_Requires **ROLE_USER** access._

Gets a list of the approved sites for the current user in `application/json` format.

```
[
    {
        "id": 1,
        "userId": "jricher",
        "clientId": "client",
        "creationDate": "2013-04-26T14:57:21-0400",
        "accessDate": "2013-04-26T14:57:21-0400",
        "timeoutDate": null,
        "allowedScopes": [
            "email",
            "phone",
            "openid"
        ],
        "whitelistedSite": null
    }
]
```

### GET /api/approved/{id}

Gets the approved site with the {id} indicated in the url, in `application/json` format. Users may only get approved sites that belong to them.

```
{
    "id": 1,
    "userId": "jricher",
    "clientId": "client",
    "creationDate": "2013-04-26T14:57:21-0400",
    "accessDate": "2013-04-26T14:57:21-0400",
    "timeoutDate": null,
    "allowedScopes": [
        "email",
        "phone",
        "openid"
    ],
    "whitelistedSite": null
}
```

### DELETE /api/approved/{id}

Deletes the approved site with the given {id} in the URL. Users may delete only their own approved sites. Any tokens associated with the approved site remain active. _Note: This behavior will likely change in a future version of the software._

The sever responds with an HTTP 200 code and a blank page on success.