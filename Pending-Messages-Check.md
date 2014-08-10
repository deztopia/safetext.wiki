Web service endpoint to return the number of unread messages that exist for a particular user. This web service is intended for third-party applications that need to poll Safe-Text for new messages.

### Overview
***
To use this web service, a user's authentication credentials (username and security code) must first be passed in a POST request. Upon success, this will return an authentication token. The authentication token can then be used in subsequent GET requests to return the number of unread messages for that user.

> _Users can find their **security code** on the Settings page of their web client interface_

### Authentication: REST Request
***
A token must first be retrieved by sending credentials in a JSON POST request to the following secure endpoint:  
https://safe-text.us/pendingcheck/. Username and security code must be sent as custom headers. Example:

POST: https://safe-text.us/pendingcheck/  
x-safetext-username: mylogin  
x-safetext-code: ccf6c897d25e5dcbd1f5c8a5b83ac458

Custom header fields:  
* **x-safetext-username**: The user's SafeText username
* **x-safetext-code**: The user's SafeText security code, obtained from the _Settings page_ of their web client

### Authentication: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and an authentication token in the data's "token" field. Example:  
```json
{
    "status": "success",
    "data": {
        "token": "157-ea4c57a3b055b154be8e52caf8d53d9b"
    }
}
```

If there was an error, an error message will be returned. Example:  
```json
{
    "status": "fail",
    "data": {
        "message": "No match"
    }
}
```

### Pending Messages Check: REST Request
***
Once a token has been received, it can be stored and used for all subsequent calls to the web service, as long as the user does not change their Safe-Text username or security code. Send the token as a custom header in a GET request to:  
https://safe-text.us/pendingcheck/. Example:

GET: https://safe-text.us/pendingcheck/  
x-safetext-checktoken: 157-ea4c57a3b055b154be8e52caf8d53d9b

Custom header fields:  
* **x-safetext-checktoken**: Token obtained in the authentication step

### Pending Messages Check: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and number of unread messages in the data's "count" field. Example:  
```json
{
    "status": "success",
    "data": {
        "count": "2"
    }
}
```

If there was an error, an error message will be returned. Example:  
```json
{
    "status": "fail",
    "data": {
        "message": "Invalid SafeText check token"
    }
}
```