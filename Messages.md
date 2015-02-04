#### Retrieve all messages

`GET /messages`

Retrieve all messages as a JSON list

For example:

```
[
  {
    "id": "54b343437f5681b404fe74a1",
    "room": {
      "id": "54b33a8f79deea2116f15c1c",
      "name": "Lobby"
    },
    "owner": {
      "id": "54b33a7a79deea2116f15c1b",
      "username": "John",
      "displayName": "John Smith",
      "avatar": "a74b7ad4ae60e8189e06b572e78366de"
    },
    "text": "This is a message",
    "posted": "2015-01-12T03:45:07.265Z"
  }
]
```

###### Query string parameters

| Parameter | Example    | Default | Description |
|-----------|------------|---------|-------------|
| room | ```54b33a8f79deea2116f15c1c``` | | Filter rooms by Room ID |
| since_id | ```54b343437f5681b404fe74a1``` | | Returns results with an ID greater than (more recent than) the specified ID. |
| since | ```2015-02-02T01:43:19Z``` | | Returns results with an posted date greater than (more recent than) the specified date. |
| skip | ```100``` | 500 | Specifies the number of messages to return |
| includes | ```owner,room``` | | Include detailed information for ```owner``` or ```room``` |

#### Create a message

`POST /messages`

POST a message to a room

For example:

```
{
  "text":"hello there, this is a message",
  "room":"54d039092fbe9a8104ad9390"
}
```

returns `201 Created` and result:

```
{
  "id": "54d044fc2fbe9a8104ad9391",
  "room": "54d039092fbe9a8104ad9390",
  "owner": "54c55225bbdccfca06cdd490",
  "text": "hello there, this is a message",
  "posted": "2015-02-03T03:48:12.600Z"
}
```

#### Create a room message

`POST /room/:room/messages`

An alternative way to POST a message to a room given its identifier `:room`

For example:

```
{
  "text":"hello there, this is a message"
}
```

returns `201 Created` and result:

```
{
  "id": "54d044fc2fbe9a8104ad9391",
  "room": "54d039092fbe9a8104ad9390",
  "owner": "54c55225bbdccfca06cdd490",
  "text": "hello there, this is a message",
  "posted": "2015-02-03T03:48:12.600Z"
}
```

#### Retrieve room messages

`GET /room/:room/messages`

Retrieve a room's messages given its identifier `:room`

```
[
  {
    "id": "54d044fc2fbe9a8104ad9391",
    "room": {
      "id": "54d039092fbe9a8104ad9390",
      "name": "Room 1"
    },
    "owner": {
      "id": "54c55225bbdccfca06cdd490",
      "username": "john",
      "displayName": "John Smith",
      "avatar": "904f7d6c946702de92b9628d2c2caf9f"
    },
    "text": "Test message",
    "posted": "2015-02-03T03:48:12.600Z"
  },
  {
    "id": "54d045392fbe9a8104ad9392",
    "room": {
      "id": "54d039092fbe9a8104ad9390",
      "name": "Room 1"
    },
    "owner": {
      "id": "54c55225bbdccfca06cdd490",
      "username": "john",
      "displayName": "John Smith",
      "avatar": "904f7d6c946702de92b9628d2c2caf9f"
    },
    "text": "Another message",
    "posted": "2015-02-03T03:49:13.168Z"
  }
]
```