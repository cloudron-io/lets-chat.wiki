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

#### Register new account

`POST /account/register`

Retrieve user information for current user

For example:

```
{
	"username": "newusername",
	"email": "some@email.com",
	"password": "PleaseUseSSLforThisFeature",
	"firstName": "Bob",
	"lastName": "Smith",
	"displayName": "New User"
}
```

returns `201 Created` and result:

```
{
    "status":"success",
    "message":"You've been registered, please try logging in now!"
}
```