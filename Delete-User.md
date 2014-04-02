In the case where a user needs to be _completely_ and irreversible deleted from SafeText, the mobile device should use the Delete User web service.

### Overview
***
This web service will completely delete a user, its settings, registered devices, sync queue, and all contacts.

### Get Settings: REST Request
***
A user can be deleted by submitting a DELETE request to the following secure REST URL:  
https://safe-text.us/api/users/. The current auth token should be sent as a custom header. Example:

DELETE: https://safe-text.us/api/users/   
x-safetext-token: 1234abcdefg1234abcdefg  

Custom header fields:  
* **x-safetext-token**: Current auth token

### Get Settings: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request. Example:  
```json
{
   "status":"success"  
}
```

