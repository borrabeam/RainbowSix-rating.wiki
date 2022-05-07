## Overview
RainbowSixSeige API is a JSON-based API that can be used to search list of character in RainbowSixSeige.



## Common Components

### Common Request Header
```
content-type: application/json
```

### Status Code
| Status Code | Description  |
|---|---|
| 200 OK | Request Successful. |
| 201 (Created) | Request successful and new resource was created.. |
| 400 Bad Request | There is an error in your Request. |
| 401 Unauthorized | Access token is invalid or not specified. |
| 403 Forbidden | The user with the associated access token does not have access to the resource. |
| 404 Not Found | Unable to get the data. |
| 500 Internal Server Error | Unable to process your request due to an internal server error. |

	
## RainbowSixSiege API

* Request: GET /api/RainbowSixSiege
* Header: 
```
content-type: application/json
```

* Response: status code 200
* Body
```
{
  "Character": [
    {
      "id": 1,
      "name": "KAPKAN",
      "side": "DEFENDER",
      "talent": "Entry Denial Device",
    },
    {
      "id": 2,
      "name": "TACHANKA",
      "side": "DEFENDER",
      "talent": "Shnukha Launcher",
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "Character": [
    {
      "id": Integer,
      "name": String,
      "side": String,
      "talent": String
    }
  ]
}
```

### Get Character by id

* Request: ```GET /api/RainbowSixSiege/id/{id}```
* Parameter: id (integer): identifier number of Character.
* Response: status code 200
* Body

```
{
  "Character": 
    {
      "id": 1,
      "name": "KAPKAN",
      "side": "DEFENDER",
      "talent": "Entry Denial Device",
    }
}

```
* Example Response:
```
{ 
  "Character": [
    {
      "id": Integer,
      "name": String,
      "side": String,
      "talent": String
    }
  ]
}
```

### Get Character by name

* Request: ```GET /api/RainbowSixSiege/name/{name}```
* Parameter: name (string): name of Character.
* Response: status code 200
* Body

```
{
  "Character": 
    {
      "id": 7,
      "name": "BANDIT",
      "side": "DEFENDER",
      "talent": "Shock Wire",
    }
}

```
* Example Response:
```
{ 
  "Character": [
    {
      "id": Integer,
      "name": String,
      "side": String,
      "talent": String
    }
  ]
}
```
### Add Character

* Request: ```POST /api/RainbowSixSiege/character```
* Parameter: 
```
id (Integer): identifier id of character.
character_name (String): identifier name of character.
side (String): side of character.
talent (String): talent of character.
```
* Response: status code 201
* Body
```
{"message": "Added success."}
```
* Example Response:
```
{"message": "String"}
```

### Update Character info

* Request: ```PUT /api/RainbowSixSiege/character```
* Parameter: 
```
id (Integer): identifier id of character.
character_name (String): identifier name of character.
side (String): side of character.
talent (String): talent of character.
```
* Response: status code 201
* Body
```
{"message": "Updated character name success."}
```
* Example Response:
```
{"message": "String"}
```

### Delete Character

* Request: ```DELETE /api/RainbowSixSiege/id/{id}```
* Parameter: 
```
id (Integer): identifier id of character.
```
* Response: status code 201
* Body
```
{"message": "Delete success."}
```
* Example Response:
```
{"message": "String"}
```
