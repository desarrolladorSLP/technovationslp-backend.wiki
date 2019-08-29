
With the API it is possible that the user send and receie messages the messages are divided in two list
* direct messages
* broadcast mesages

## Send messages

### Request

* Method: POST
* Roles allowed: *
* URL: https://{{TECHNOVATIONSLP_URL}}/api/messages/send
* Header:
  * Authorization. access_token (Bearer)
* Body: content-type = application/json
```json
{
   "users": "<list of users id>",
   "subject": "<title of the message>",
   "body": "<body of the message>"
}
```

### Response
Message send including new id
```json
{
   "id": "2f07f87e-9572-4c5b-89ca-b6a812888e23",
   "subject": "<title of the message>",
   "body" : "<body of the message>",
   "timestamp": "YYYY-MM-DDTHH:mm:ss.sss"
}
```

## List messages

List all messages in two list

### Request 

* Method: GET
* Roles allowed: *
* URL :https://{{TECHNOVATIONSLP_URL}}/api/messages

### Response

List of messages with below structure

```json
{
  "directMessages": [
      {
        "sender": "sender name",
        "senderImage": "url for retrieve image",
        "subject": "title of the message",
        "body": "body of the message",
        "timestamp":  "YYYY-MM-DDTHH:mm:ss.sss"
      }, {"..."}
  ],
  "broadcastMessages": [
      {
        "sender": "sender name",
        "senderImage": "url for retrieve image",
        "subject": "title of the message",
        "body": "body of the message",
        "timestamp":  "YYYY-MM-DDTHH:mm:ss.sss"
      }, {"..."}
  ]
}
```