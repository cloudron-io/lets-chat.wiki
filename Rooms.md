## Table of Contents
* [`GET /rooms`](#get-rooms)
* [`POST /rooms`](#post-rooms)
* [`GET /rooms/:room`](#get-roomsroom)
* [`PUT /rooms/:room`](#put-roomsroom)
* [`GET /rooms/:room/users`](#get-roomsroomusers)

## `GET /rooms`

Retrieve all rooms in a JSON list

For example:

```
[
  {
    "id": "54b881cc1d0e11af0e0180f9",
    "slug": "lobby",
    "name": "Lobby",
    "description": "Come and chat here first",
    "lastActive": "2015-01-31T03:12:03.581Z",
    "created": "2015-01-16T03:13:16.588Z",
    "owner": "54b78f39ab48031b077e1f80"
  }
]
```

## `POST /rooms`

Creates a new room.

For example, POSTing the following

```
{
  "slug": "room1",
  "name": "Room 1",
  "description": "My Room #1"
}
```

will return a `201 Created` and the room details:

```
{
  id: "54d039092fbe9a8104ad9390"
  slug: "room1"
  name: "Room 1"
  description: "My Room #1"
  lastActive: "2015-02-03T02:57:13.097Z"
  created: "2015-02-03T02:57:13.097Z"
  owner: "54c55225bbdccfca06cdd490"
}
```

## `GET /rooms/:room`

Retrieve information about a room given its identifier `:room`

For example:

`GET /rooms/54d039092fbe9a8104ad9390`

returns

```
{
  id: "54d039092fbe9a8104ad9390"
  slug: "room1"
  name: "Room 1"
  description: "My Room #1"
  lastActive: "2015-02-03T02:57:13.097Z"
  created: "2015-02-03T02:57:13.097Z"
  owner: "54c55225bbdccfca06cdd490"
}
```

## `PUT /rooms/:room`

Update the details of a room

For example,

`PUT /rooms/54d039092fbe9a8104ad9390`

with data

```
{
  "slug": "room1",
  "name": "Room 1",
  "description": "Your room"
}
```

returns `200 OK` and response:

```
{
  id: "54d039092fbe9a8104ad9390",
  slug: "room1",
  name: "Room 1",
  description: "Your room",
  lastActive: "2015-02-03T02:57:13.097Z",
  created: "2015-02-03T02:57:13.097Z",
  owner: "54c55225bbdccfca06cdd490"
}
```

## `GET /rooms/:room/users`

Get the list of active users subscribed to a room

For example,

```
[
  {
    "id": "54c55225bbdccfca06cdd490",
    "firstName": "John",
    "lastName": "Smith",
    "username": "john",
    "displayName": "John Smith",
    "avatar": "904f7d6c946702de92b9628d2c2caf9f",
    "room": "54d039092fbe9a8104ad9390"
  }
]
```