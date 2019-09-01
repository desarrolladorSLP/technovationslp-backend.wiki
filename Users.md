# User

With the API it is possible to list all inactive/active users as well as `active` an user assigning him/her a set of ROLES

## List inactive users

### Request

* Method: GET
* Roles allowed: ADMINISTRATOR
* URL: https://{{TECHNOVATIONSLP_URL}}/api/user/inactive
* Headers:
  * Authorization. access_token (Bearer)

### Response

List of users with below structure:

```json
[
    {
        "id": "835102e8-470d-4a8e-9ae0-0a5dc898b02a",
        "name": "Ivan Uresti",
        "preferredEmail": "ivan.uresti@gmail.com",
        "imageUrl": "http://image.png",
        "enabled": false,
        "validated": false,
        "roles": [
        ]
    }
]
```

## List active users

### Request

* Method: GET
* Roles allowed: ADMINISTRATOR
* URL: https://{{TECHNOVATIONSLP_URL}}/api/user/active
* Headers:
  * Authorization. access_token (Bearer)

### Response

List of users with below structure:

```json
[
    {
        "id": "835102e8-470d-4a8e-9ae0-0a5dc898b02a",
        "name": "Ivan Uresti",
        "preferredEmail": "ivan.uresti@gmail.com",
        "phoneNumber":"1234566712",
        "imageUrl": "http://image.png",
        "enabled": true,
        "validated": true,
        "roles": [
           "ROLE_STAFF", "ROLE_MENTOR"
        ]
    }
]
```

## List information for logged user

### Request

* Method: GET
* Roles allowed: *
* URL: https://{{TECHNOVATIONSLP_URL}}/api/user/me
* Headers:
  * Authorization. access_token (Bearer)

### Response

Users object with below structure:

```json
{
    "id": "835102e8-470d-4a8e-9ae0-0a5dc898b02a",
    "name": "Ivan Uresti",
    "preferredEmail": "ivan.uresti@gmail.com",
    "phoneNumber":"1234566712",
    "imageUrl": "http://image.png",
    "enabled": true,
    "validated": true,
    "roles": [
        "ROLE_STAFF", "ROLE_MENTOR"
    ]
}
```

## Update information for logged user

### Request

* Method: POST
* Roles allowed: *
* URL: https://{{TECHNOVATIONSLP_URL}}/api/user/me
* Headers:
  * Authorization. access_token (Bearer)
* Body:(content-type: application/json)
```json
{
    "id": "835102e8-470d-4a8e-9ae0-0a5dc898b02a",
    "name": "Ivan Uresti",
    "imageUrl": "http://image.png",
    "preferredEmail": "ivan.uresti@gmail.com",
    "phoneNumber":"1234566712"
}
```

### Response

Users object with below structure:

```json
{
    "id": "835102e8-470d-4a8e-9ae0-0a5dc898b02a",
    "name": "Ivan Uresti",
    "preferredEmail": "ivan.uresti@gmail.com",
    "phoneNumber":"1234566712",
    "imageUrl": "http://image.png",
    "enabled": true,
    "validated": true,
    "roles": [
        "ROLE_STAFF", "ROLE_MENTOR"
    ]
}
```


## Activate an user

### Request

* Method: POST
* Roles allowed: ADMINISTRATOR
* URL: https://{{TECHNOVATIONSLP_URL}}/api/user/activate
* Headers:
  * Authorization. access_token (Bearer)
* Body: (content-type: application/json)
```json
{
    "id": "2c1928f7-1cba-4a07-8a73-17b8aaa090e0",
    "enabled": true,
    "roles": [
         "ROLE_ADMINISTRATOR"
    ]
}
```

Where
* id. Corresponds to the user id being activated
* enabled. Under activation process it is possible to enable the user or keep it disabled
* roles. List of role names to be assigned to the user. 

### Response
200 - OK
no body
