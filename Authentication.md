In order to [synchronize](Sync-Protocol) with the server, the SafeText mobile app user must log in with an account username and password. The mobile app must **authenticate** with the server's secure REST API and obtain an authentication token to use in all subsequent API calls. This step also registers the mobile device if it is being used for the first time.

### Overview
***
SafeText is a secure application and it is important to authenticate all API calls with a unique token obtained from the server by providing a user's account username and password. This authentication step effectively logs the mobile app user into SafeText.

> _If this is the first time a particular device has authenticated, the device will be sent all on-server records in the subsequent sync. The only other time authentication should be called is if the current token has expired (i.e. the user has logged out). Calling the authentication webservice while a valid token exists will effectively **re-init** the device (its sync queue will be cleared and all on-server records will be sent to the device in the next sync)._

### Mobile Device Requirements: Database
***
1. The mobile device needs to generate and store a unique device signature. Previously this was a UDID in iOS, but this has been deprecated by Apple. One strategy is to use CFUUIDCreate to generate the signature, and then store this value in NSUserDefaults. This signature should NOT change for the device. This enables the user to uninstall the app, then reinstall it at a later time, and have the device still be recognized.

### Authentication: Steps
***
Use case: A user initiates the mobile app, and no stored authorization token exists. This indicates that the user has not yet logged in, has logged out, or that the previous token has expired.

1. Request user's username and password via input form.
2. Check if a unique signature for the device exists. If not, generate one (i.e. using CFUUIDCreate in iOS), and store. _NOTE: This must be unique for each device_
3. Submit REST request to the REST URL (see below)
4. Parse JSON response to obtain the auth token. Store auth token for use with all subsequent API calls.

### Authentication: REST Request
***
Authentication requests should be submitted as a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/auth/. User-obtained username and password should be sent as custom headers. Example:

POST: https://safe-text.us/api/auth/   
x-safetext-username: testuser2014  
x-safetext-password: testpass
```json
{ 
   "device_signature":"8B2500B8-7FA8-F53E-8UCF-C8KAE74FB48U",
   "device_description":"iPhone 5",
   "ios_id":"38W940HF390AH3493098AB33987B389",
   "android_id":""
}
```

Custom header fields:  
* **x-safetext-username**: Username provided by app user
* **x-safetext-password**: Password provided by app user

Data fields:  
* **device_signature**: Unique device signature generated and stored on the device. This should never change for the device
* **device_description**: A description of the device (i.e. iPhone 4S or iPad 2). This will be reflected on the web client settings for easy identification in the case of using multiple devices
* **ios_id**: iOS-generated "device token" to support Apple Push Notifications. Required for an iOS device
* **android_id**: Android-generated "registration ID" to support Android Push Notifications. Required for an Android device

### Authentication: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the newly generated auth token as well as the user's contact Key on the server. Example:  
```json
{
   "status":"success",  
   "data":  
     {  
       "token":"1234abcdefg1234abcdefg",
       "user":"87"
     }  
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",  
   "data":  
     {  
       "message":"No match found for that username and password" 
     }  
}
```

### Authentication: LOGOUT
***
When a user opts to logout, the server will expire the auth token and the mobile app should remove the auth token from the device completely. The user will be required to login again (authenticate again) for the mobile app to make subsequent API calls.
Logout requests should be submitted as a JSON POST request to the following secure REST URL, passing the auth token to expire:  
https://safe-text.us/api/expireauth/. Example:

POST: https://safe-text.us/api/expireauth/  
```json
{
   "token":"1234abcdefg1234abcdefg"
}
```

After logging out, the auth token cannot be used again.