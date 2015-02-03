#### Retrieve account information

`GET /account`

Retrieve user information for current user

For example:

```
{
    "id": "54b33a7a79deea2116f15c1b",
    "firstName": "bob",
    "lastName": "smith",
    "username": "bsmith",
    "displayName": "bob smith",
    "avatar": "a74b7ad4ae60e8189e06b572e78366de"
}
```

#### Generate new API token

`POST /account/token/generate`

Generate a new API token

For example:

```
{
    status: "success"
    message: "Token generated."
    token: "NTRjNTUyMjViYmRjY2ZjYTA2Y2RkNDkwOmEyNTc0YjIyOGFiYmExMjQwZmZiYWQyM2VmOGJiZDBlNTc2NGU4MWFmNTJkN2U4Mw=="
}
```

#### Revoke API token

`POST /account/token/revoke`

Revoke existing API token

For example:

```
{
    "status":"success",
    "message":"Token revoked."
}
```