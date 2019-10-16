# Session
With the API is possible create, read and update sessions.

## Add session

### Request

* Method: POST
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session
* Headers:
    * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
  "date": "2020-02-24",
  "startTime": "08:00",
  "endTime": "13:00",
  "title": "Session 1",
  "notes": "notes",
  "location": "Nearsoft",
  "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
}
```

### Response

Session created including new id:

``` json
{
  "id": "117fc16d-06c2-47a0-b588-425d7437a950",
  "date": "2020-02-24",
  "startTime": "08:00",
  "endTime": "13:00",
  "title": "Session 1",
  "notes": "notes",
  "location": "Nearsoft",
  "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
}
```

## Update session

### Request

* Method: PUT
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session
* Headers: 
  * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
  "id": "117fc16d-06c2-47a0-b588-425d7437a950",
  "date": "2020-02-24",
  "startTime": "08:00",
  "endTime": "13:00",
  "title": "<new tettle>",
  "notes": "notes",
  "location": "Nearsoft",
  "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
}
```
### Response

Session updated
```json
{
  "id": "117fc16d-06c2-47a0-b588-425d7437a950",
  "date": "2020-02-24",
  "startTime": "08:00",
  "endTime": "13:00",
  "title": "<new tettle>",
  "notes": "notes",
  "location": "Nearsoft",
  "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
}
```

## Delete session

### Request

* Method: DELETE
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/{sessionId}
* Headers: 
  * Authorization. access_token (Bearer)

### Response
200 (no body) or 409 (conflict) can't delete the session


## List all sessions

### Request
* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session
* Headers: 
  * Authorization. access_token (Bearer)

### Response
List of sessions with below structure
```json
[
  {
      "id": "117fc16d-06c2-47a0-b588-425d7437a950",
      "date": "2020-02-24",
      "startTime": "08:00",
      "endTime": "15:00",
      "title": "Segunda sesión",
      "notes": "Quemando  tarjetas",
      "location": "Nearsoft",
      "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
  },
]
```

## Read a single session

### Request 

* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/{session-id}
* Headers:
  * Authorization. access_token (Bearer)

### Response

Session or 404 (not found)

```json
{
  "id": "117fc16d-06c2-47a0-b588-425d7437a950",
  "date": "2020-02-24",
  "startTime": "08:00",
  "endTime": "15:00",
  "title": "Segunda sesión",
  "notes": "Quemando  tarjetas",
  "location": "Nearsoft",
  "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
}
```

## Read sessions by batch

### Request
* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/batch/{batch-id}
* Headers:
  * Authorization. access_token (Bearer)

### Response
List of sessions by batch

```json
[
  {
      "id": "117fc16d-06c2-47a0-b588-425d7437a950",
      "date": "2020-02-24",
      "startTime": "08:00",
      "endTime": "15:00",
      "title": "Segunda sesión",
      "notes": "Quemando  tarjetas",
      "location": "Nearsoft",
      "batchId": "3331d9b1-211c-45b5-859c-e92686bbaf77"
  },
]
```

## Confirm attendance to a session

### Request
* Method: POST
* Roles allowed: TECKER, STAFF, MENTOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/confirm/{session-id}
* Headers:
  * Authorization. access_token (Bearer)

### Response 

200 (no body) or 409 (conflict) user has been confirmed already

## List all users confirmed in a specific session

### Request
* Method: GET
* Roles allowed: ADMINISTRATOR, STAFF, MENTOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/people/{session-id}
* Headers: 
  * Authorization. access_token (Bearer)

### Response
```json
[
  {
    "id": "14bc9831-624b-49e6-9d4e-19fb30708dd5",
    "name": "user4",
    "preferredEmail": "user4@mail.com",
    "pictureUrl": "/fake-pictures/user4.jpg",
    "enabled": true,
    "validated": true,
    "roles": [
         {
            "name": "ROLE_TECKER",
            "description": "Main consumers of the programs provided by the organization, for many of the programs they are supposed to be kids"
         }
    ]
  },
]
```

## List staff confirmed in a specific session

### Request
* Method: GET
* Roles allowed: PARENT, TECKER
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/staff/{session-id}
* Headers: 
  * Authorization. access_token (Bearer)

### Response
```json
[
  {
    "id": "14bc9831-624b-49e6-9d4e-19fb30708dd5",
    "name": "user1",
    "preferredEmail": "user1@mail.com",
    "pictureUrl": "/fake-pictures/user1.jpg",
    "enabled": true,
    "validated": true,
    "roles": [
         {
            "name": "ROLE_ADMINISTRATOR",
            "description": "People guiding the programs. An administrator belongs to staff as well"
         }
    ]
  },
]
```
