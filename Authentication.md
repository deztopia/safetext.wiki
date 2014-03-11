In order to **synchronize** with the server, the SafeText mobile app user must log in with a account username and password. The mobile app must **authenticate** with the secure REST API and obtain an authentication token to use in all subsequent API calls.

### Overview
***
SafeText is a secure application and it is important to authenticate all API calls with a unique token obtained from the server by providing a user's account username and password. This authentication step effectively logs the mobile app user into SafeText.

### Authentication: REST Request
***
Authentication requests should be submitted as a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/authenticate/

Request Body Example:  
```json
{
   "username":"testuser2014",  
   "password":"testpass",  
   "device":"13"
}
```

Data fields:  
* **username**: Username provided by app user
* **password**: Password provided by app user
* **device**: SafeText device ID obtained via device registration

### Authentication: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the newly generated auth token. Example:  
```json
{
   "status":"success",  
   "data":  
     {  
       "token":"1234abcdefg1234abcdefg"  
     }  
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",  
   "data":  
     {  
       "message":"Incorrect password" 
     }  
}
```