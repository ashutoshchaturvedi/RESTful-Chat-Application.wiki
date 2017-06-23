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

***

### Register User  
```diff
- POST /api/users/register
```
This will register the new user in the application.  
#### Allowed for  
* Everyone  
#### Using cURL  
```
curl -X POST \
  http://localhost:8080/api/users/register \
  -H 'content-type: application/json' \
  -d '{
	"email" : "john@smith.edu",
	"password" : "123456",
	"firstName": "john",
	"lastName" : "smith"
}'
```
#### Response Example  
```
User registered! The new user id is: 1
```  
***


### Get User  
```diff
- GET /api/users/{user_id}
```
This will return all the information about the *user_id*  
#### Allowed for  
* Everyone  
#### Using cURL  
```
curl -X GET \
  http://localhost:8080/api/users/1
```
#### Response Example  
```
User [id=1, email=John@smith.com, firstName=John, lastName=smith]
```  
***


### Get Users  
```diff
- GET /api/users/getUsers
```
This will return information about all the users present.  
#### Allowed for  
* Everyone  
#### Using cURL  
```
curl -X GET \
  http://localhost:8080/api/users/getUsers \
```
#### Response Example  
```
[
    {
        "id": 1,
        "email": "john@smith.edu",
        "firstName": "john",
        "lastName": "smith"
    },
    {
        "id": 2,
        "email": "smith@ncsu.edu",
        "firstName": "smith",
        "lastName": "john"
    }
]
```  
***

  
### Edit User Profile  
```diff
- PUT /api/users/editProfile/{user_id}
```
This will allow owner to edit its own user profile.  
#### Allowed for  
* User  
#### Using cURL  
```
curl -X PUT \
-u john@smith.com:123456 \
-H "Content-Type: application/json" \
-d '{ "firstName": "johnson", "lastName" : "smith"}' \
http://localhost:8080/api/users/editProfile/1
```
#### Response Example  
```
User updated successfully
```