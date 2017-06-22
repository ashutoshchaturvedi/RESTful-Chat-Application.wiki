# Users  
API to get information about existing user, register new user and edit existing user.  
### JSON Format  
Users are JSON objects with below format:  
| **Name**  | **Type** | **Read-Only** | **Description**                 |  
|-----------|----------|---------------|---------------------------------|  
| id        | integer  | yes           | The unique user id of a user    |  
| email     | string   | no            | The unique email id of the user |  
| password  | string   | yes           | The password of the user        |  
| firstName | string   | no            | First Name of the user          |  
| lastName  | string   | no            | Last Name of the user           |  
| role      | string   | yes           | Internal Role of the user       |  
  
| Name      | Type    | Read-Only | Description                     |
|-----------|---------|-----------|---------------------------------|
| id        | integer | yes       | The unique user id of a user    |
| email     | string  | no        | The unique email id of the user |
| password  | string  | yes       | The password of the user        |
| firstName | string  | no        | First Name of the user          |
| lastName  | string  | no        | Last Name of the user           |
| role      | string  | yes       | Internal Role of the user       |
