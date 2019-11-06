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

## Delete batch

### Request
* Method: DELETE
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch/{batchId}
* Headers: 
  * Authorization. access_token (Bearer)

### Response
200 (no body) or 409 (conflict) can't delete the batch

## List all batches

### Request
* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch
* Headers: 
  * Authorization. access_token (Bearer)

### Response
List of batches with below structure
```json
[
   {
      "id": "f4f166a6-49c5-4fd8-ac89-02fd34cc2e30",
      "name": "Teckers 2020",
      "startDate": "2020-02-20",
      "endDate": "2020-07-20",
      "notes": "Notes for teckers 2020",
      "programId": "a3d2a628-b291-4079-bbb9-e81235a22d61"
   },
   {
      "id": "f4f166a6-49c5-4fd8-ac89-02fd34cc2e30",
      "name": "Teckers 2021",
      "startDate": "2021-04-15",
      "endDate": "2021-09-15",
      "notes": "Notes for teckers 2021",
      "programId": "b7d4a758-b127-5789-cba9-e81235a62d61"
   },
]
```

## Read a single batch

### Request 

* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch/{batchId}
* Headers:
  * Authorization. access_token (Bearer)

### Response

Batch 404 (not found)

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

## Read batches by program
### Request
* Method: GET
* Roles allowed: *
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch/program/{programId}
* Headers:
  * Authorization. access_token (Bearer)

### Response
List of batches by program

```json
[
  {
      "id": "f4f166a6-49c5-4fd8-ac89-02fd34cc2e30",
      "name": "Teckers 2020",
      "startDate": "2020-02-20",
      "endDate": "2020-07-20",
      "notes": "Notes for teckers 2020",
      "programId": "a3d2a628-b291-4079-bbb9-e81235a22d61"  
  },
]
```

## Register teckers to a batch
### Request
* Method: POST
* Roles allowed: ADMINISTRATOR
* URL: http://{{TECHNOVATIONSLP_URL}}/api/batch/register
* Headers:
  * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
   "batchId": "f4f166a6-49c5-4fd8-ac89-02fd34cc2e30",
   "register":[
        "eba170a6-f74f-41eb-a4f3-a7c7951829d9",
   	"a9f7a9f3-9c96-41f0-8dff-27eccfeb8dbe"
    ],
   "unregister":[
        "9caa85aa-2939-4ce9-b21d-c1ea342d6b47"
    ]
}
```
### Response
200 (no body)