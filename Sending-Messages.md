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
   "timestamp":"1451909040860",
   "recipients":["27"],
   "content":"I'm here. Where are you?",
   "is_important":"0",
   "is_draft":"0",
   "lifetime":"24",
   "image":""
}
```

Custom header fields:  
* **x-safetext-token**: Current auth token

Data fields:  
* **timestamp**: Current time in Millie Seconds .
* **recipients**: Array of user IDs (contact Keys) of recipient contacts. Currently, only one recipient is supported.
* **content**: Message text
* **is_important**: Is this message flagged as important? Supported values: 0,1
* **is_draft**: Is this a draft? Supported values: 0,1
* **lifetime**: Number of hours until this message will expire. Default is 24, unless user has specified smaller. Cannot be more than 24.
* **image**: Safe-Text image key of an attached image (optional). The key is obtained by uploading an image file to the [Images](Images) web service.


### Send Messages: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the newly generated message UID in the "key" field. Example:  
```json
{
   "timestamp":"1451909040860",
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
**The _token_ Field**  
Note that the server’s response in this example includes the auth token that was set in the header of the request in the token field. This token may change or be cleared! The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.

**Messages Received From Unknown Senders**  
If a message is received by a user but the sender is not yet a contact of the recipient user, then the sender will _automatically_ be added as a contact for the recipient user when the message is sent. This allows the recipient to see who sent them the message as a contact. If the recipient user no longer wishes to receive messages from the sender, the sender's contact can be blocked.