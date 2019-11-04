# Batch
With the API is possible create, read and update batches.

## Add batch

### Request

* Method: POST
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch
* Headers:
    * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
   "name":"Teckers 2020",
   "startDate": "2020-02-20",
   "endDate": "2020-07-20",
   "notes": "Notes for teckers 2022",
   "programId": "a3d2a628-b291-4079-bbb9-e81235a22d61"
}
```
### Response
Batch created including new id:
```json
{
   "id": "f4f166a6-49c5-4fd8-ac89-02fd34cc2e30",
   "name": "Teckers 2020",
   "startDate": "2020-02-20",
   "endDate": "2020-07-20",
   "notes": "Notes for teckers 2022",
   "programId": "a3d2a628-b291-4079-bbb9-e81235a22d61"
}
```

## Update batch

### Request

* Method: PUT
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch
* Headers:
    * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
   "id": "81b70b2f-c447-4d0a-a62c-57aba47e618a",
   "name": "Technovation 2021",
   "startDate": "2021-01-20",
   "endDate": "2021-06-20",
   "notes": "Notes for technovation 2021 - 2021",
   "programId": "024441e8-12a0-4111-8272-d898ebf867a3"
}
```

### Response
Batch updated
```json
{
   "id": "81b70b2f-c447-4d0a-a62c-57aba47e618a",
   "name": "Technovation 2021",
   "startDate": "2021-01-20",
   "endDate": "2021-06-20",
   "notes": "Notes for technovation 2021 - 2021",
   "programId": "024441e8-12a0-4111-8272-d898ebf867a3"
}
```
