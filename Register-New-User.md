Web service to allow a new account/user to be registered with Safe-Text.

### Overview
***
In order to use the app, a user must be registered. Previously, this was only allowed via the web client but this web service has been provided to allow for mobile registration as well. This step registers the new user's device as a new device and sets up a new account using the passed credentials.

### Mobile Device Requirements: Database
***
1. The mobile device needs to generate and store a unique device signature. Previously this was a UDID in iOS, but this has been deprecated by Apple. One strategy is to use CFUUIDCreate to generate the signature, and then store this value in NSUserDefaults. This signature should NOT change for the device. This enables the user to uninstall the app, then reinstall it at a later time, and have the device still be recognized.

### User Registration: Steps
***
Use case: A user completes a registration form such as the one available on the web client (https://safe-text.us/auth/register) and submits.

1. Request user's details via the input form.
2. Check if a unique signature for the device exists. If not, generate one (i.e. using CFUUIDCreate in iOS), and store. _NOTE: This must be unique for each device_
3. Submit REST request to the REST URL (see below)
4. Parse JSON response to obtain the auth token. Store auth token for use with all subsequent API calls.

### User Registration: REST Request
***
User registration requests should be submitted as a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/users/. Username and password as selected by the user should be sent as custom headers. Example:

POST: https://safe-text.us/api/users/   
x-safetext-username: testuser2014  
x-safetext-password: testpass
```json
{ 
   "device_signature":"8B2500B8-7FA8-F53E-8UCF-C8KAE74FB48U",
   "device_description":"iPhone 5",
   "ios_id":"38W940HF390AH3493098AB33987B389",
   "android_id":"",
   "name":"John Tester",
   "email":"john@tester.com"
}
```

Custom header fields:  
* **x-safetext-username**: Username selected by app user
* **x-safetext-password**: Password selected by app user

Data fields:  
* **device_signature**: Unique device signature generated and stored on the device. This should never change for the device
* **device_description**: A description of the device (i.e. iPhone 4S or iPad 2). This will be reflected on the web client settings for easy identification in the case of using multiple devices
* **ios_id**: iOS-generated "device token" to support Apple Push Notifications. Required for an iOS device
* **android_id**: Android-generated "registration ID" to support Android Push Notifications. Required for an Android device
* **name**: Name as provided by app user
* **email**: Email as provided by app user

### User Registration: REST Response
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
       "message":"That username is already taken" 
     }  
}
```