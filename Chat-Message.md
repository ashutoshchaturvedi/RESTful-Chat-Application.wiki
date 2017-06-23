# Chat Message  
This API can be used to retrieve the messages by a user or send a message to another user.  
### JSON Format  
Chat messages are JSON objects with below format:   
 
| Name            | Type     | Read-Only | Description                          |
|-----------------|----------|-----------|--------------------------------------|
| id              | integer  | yes       | The unique message id of the message |
| authorUserId    | integer  | no        | The user id of the sender            |
| recipientUserId | integer  | yes       | The user id of the receiver          |
| message         | string   | no        | Text of the chat message             |
| timestamp       | datetime | no        | Time of the message                  |  


***
### Get Message  
```diff
- GET /api/chat/getMessage  
```
Returns all the messages received by the authorized request user.  
#### Allowed for  
* User  
#### Using cURL  
```
curl -X GET \
-u john@smith.edu:123456 \
-H "Content-Type: application/json" \
http://localhost:8080/api/chat/getMessage  
```
#### Response Example  
```
[
    {
        "id": 5,
        "message": "hello there John, how are you",
        "timestamp": "2017-06-22",
        "authorUserId": {
            "id": 2,
            "email": "smith@ncsu.edu",
            "firstName": "smith",
            "lastName": "john"
        }
    },
    {
        "id": 6,
        "message": "Dinner tonight?",
        "timestamp": "2017-06-22",
        "authorUserId": {
            "id": 2,
            "email": "smith@ncsu.edu",
            "firstName": "smith",
            "lastName": "john"
        }
    }
]
```
***


### Send Message  
```diff
- POST /api/chat/sendMessage  
```
Sends the chat message to the used defined in the request body.
#### Allowed for  
* User  
#### Using cURL  
```
curl -X POST \
  -u john@smith.edu:123456 \
  -H 'content-type: application/json' \
  -d '{
	"recipientUserId" : 2,
	"message" : "hello there, how are you"
	}' \
http://localhost:8080/api/chat/sendMessage
```
#### Response Example  
```
Message Posted
```