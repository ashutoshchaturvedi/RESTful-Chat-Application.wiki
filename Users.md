# Users  
API to get information about existing user, register new user and edit existing user.  
### JSON Format  
Users are JSON objects with below format:  
 
| Name      | Type    | Read-Only | Description                     |
|-----------|---------|-----------|---------------------------------|
| id        | integer | yes       | The unique user id of a user    |
| email     | string  | no        | The unique email id of the user |
| password  | string  | yes       | The password of the user        |
| firstName | string  | no        | First Name of the user          |
| lastName  | string  | no        | Last Name of the user           |
| role      | string  | yes       | Internal Role of the user       |

### Get User  
```diff
- GET /api/users/{user_id}
```
This will return all the information about the user id *user_id*  
#### Allowed for  
* Everyone  
#### Using cURL  
```
curl -X GET \
  http://localhost:8080/api/users/1 \
  -d '{
	"firstName": "sameer",
	"lastName" : "sharma"
}'
```
#### Response Example  
```
User [id=1, email=John@smith.com, firstName=John, lastName=smith]
```