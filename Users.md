#### Retrieve all users

`GET /users`

Retrieve the list of users

For example:

```
[
    {
        "id": "54b33a7a79deea2116f15c1b",
        "firstName": "bob",
        "lastName": "smith",
        "username": "bsmith",
        "displayName": "bob smith",
        "avatar": "a74b7ad4ae60e8189e06b572e78366de"
    },
    {
        "id": "54b89420e6304b1710b9d014",
        "firstName": "john",
        "lastName": "smith",
        "username": "jsmith",
        "displayName": "John Smith",
        "avatar": "1d858d36969bc5baa2176a8fde925132"
    }
]
```

#### Retrieve a user

`GET /users/:user`

Retrieve user information given its `:user` identifier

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