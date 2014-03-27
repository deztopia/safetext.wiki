New messages are sent from a device using the **Send Messages** web service, documented here. Messages are received and updated using the [Sync](Sync-Protocol) web service.

### Overview
***
Messages are sent from one user to another using the **Send Messages** web service. They will be received by the recipient during the recipient user's next device [sync](Sync-Protocol).

### Send Messages: REST Request
***
Messages should be sent by submitted as a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/messages/. The current auth token should be sent as a custom header. Example:

POST: https://safe-text.us/api/messages/   
x-safetext-token: 1234abcdefg1234abcdefg  
```json
{ 
   "recipients":["27"],
   "content":"I'm here. Where are you?",
   "is_important":"0",
   "is_draft":"0",
   "lifetime":"24"
}
```

Custom header fields:  
* **x-safetext-token**: Current auth token

Data fields:  
* **recipients**: Array of user IDs (contact Keys) of recipient contacts. Currently, only one recipient is supported.
* **content**: Message text
* **is_important**: Is this message flagged as important? Supported values: 0,1
* **is_draft**: Is this a draft? Supported values: 0,1
* **lifetime**: Number of hours until this message will expire. Default is 24, unless user has specified smaller. Cannot be more than 24.


### Send Messages: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the newly generated message UID in the "key" field. Example:  
```json
{
   "status":"success",
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "key":"2342"
     }  
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "message":"Recipient is not accepting messages unless sender is whitelisted" 
     }  
}
```