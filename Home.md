# Welcome to the RESTful-Chat-Application  
## Introduction  
This is the documentation for the RESTful Chat API. The details provided contain information about endpoints, usage and restrictions.  
The endpoints are stated with HTTP method for the request along with the URI.  
> Example,  
> `GET /api/users/user1`  

To get the full endpoint in browser, URL will be:  
`https://www.localhost:8080/api/users/user1`  
  
The examples in the rest of the documentation will be based on [cURL](https://curl.haxx.se/docs/manpage.html) commands. These can be run on command line such as in Terminal of a Linux system to make the respective request. In windows, the commands need to be slightly modified.  
  
`{}` is used as placeholder for which the user is required to supply a value.  
## Security and Authentication  
The Chat API is SSL based and require a user to register with the application before making any subsequent API call. The user must authorize against the API using basic authorization with his/her username and password credentials.  
### Basic Authorization  
Below is the format for the basic authorization  

`{email_id}:{password}`  
> Example,  
> `curl -u user1@mymail.com:password123 https:/localhost:8080/api/users/user1`
  
## Request Format  
The request need to be in *JSON* format. The PUT and POST requests need to have `Content-Type: application/json` set in the header field of the request.`Accept: application/json` need to be set in all the requests header field.  
  
## Response Format  
The application responds with HTTP status code 200 for successful requests. The result set of response will be in *JSON* form in the response body.  
> Example,
> ```
> [
>    {
>        "id": 1,
>        "email": "john@smith.edu",
>        "firstName": "john",
>        "lastName": "smith"
>    }
>]
>```

