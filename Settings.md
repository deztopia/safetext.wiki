User settings are stored on the server and can be get/put by the mobile app using the Settings web service, outlined here.

### Overview
***
User settings get/put.

### Get Settings: REST Request
***
Messages can be obtained by submitting a GET request to the following secure REST URL:  
https://safe-text.us/api/settings/. The current auth token should be sent as a custom header. Example:

GET: https://safe-text.us/api/settings/   
x-safetext-token: 1234abcdefg1234abcdefg  

Custom header fields:  
* **x-safetext-token**: Current auth token

### Get Settings: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the user's settings. Example:  
```json
{
   "status":"success",
   "token":"1234abcdefg1234abcdefg",
   "data":  
     {  
       "id":"87",
       "username":"testuser",
       "firstname":"Test",
       "lastname":"User",
       "pass":"1234",
       "email":"test@testie.com",
       "phone":"444-123-1234",
       "date_added":"2004-06-12",
       "date_last_pass_update":"2012-05-12",
       "language":"en",
       "notifications_on":"1",
       "whitelist_only":"0",
       "enable_panic":"1",
       "subscription_level":"1"
     }  
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",  
   "data":  
     {  
       "message":"Token is not valid. Re-authentication required" 
     }  
}
```

### SET Settings: REST Request
***
Settings can be updated by submitted a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/settings/. The current auth token should be sent as a custom header. Example:

POST: https://safe-text.us/api/settings/   
x-safetext-token: 1234abcdefg1234abcdefg  
```json
{ 
   "username":"testuser",
   "pass":"1234567",
   "firstname":"Test",
   "lastname":"User",
   "email":"test@testie.com",
   "phone":"444-123-1234",
   "language":"en",
   "notifications_on":"1",
   "whitelist_only":"0",
   "enable_panic":"1",
   "subscription_level":"1"
}
```

Custom header fields:  
* **x-safetext-token**: Current auth token

Data fields (one or more may be submitted to update):  
* **username**: Account username. Server may place restrictions on changing the username (i.e. not allow unless admin override)
* **pass**: New password (you can leave empty to keep old password)
* **firstname**: User's first name, as will be displayed when doing a directory search
* **lastname**: User's last name, as will be displayed when doing a directory search
* **email**: User's email address (optional)
* **phone**: User's phone number (optional)
* **language**: Language code to set default language. i.e. "en", "es". Currently only "en" is supported.
* **notifications_on**: Enable activity notifications? Supported values: 0,1
* **whitelist_only**: Only allow whitelisted contacts to view and message? Supported values: 0,1
* **enable_panic**: Enable panic button on app login screen? Supported values: 0,1
* **subscription_level**: Key of the user's subscription level record

### Set Settings: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request. Example:  
```json
{
   "status":"success",
   "token":"1234abcdefg1234abcdefg"
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",
   "token":"1234abcdefg1234abcdefg",
   "data":  
     {  
       "message":"Username is already taken" 
     }  
}
```

**The _token_ Field**  
Note that the server’s response in these examples includes the auth token that was set in the header of the request in the token field. This token may change or be cleared! The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.