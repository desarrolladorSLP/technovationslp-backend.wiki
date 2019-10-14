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
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/<session-id>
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
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/batch/<batch-id>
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
* URL: http://{{TECHNOVATIONSLP_URL}}/api/session/confirm/<session-id>
