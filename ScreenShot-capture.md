New Screen Shot messages are sent from a device using the **ScreenCapture** web service, documented here. Messages are received and updated using the [Sync](Sync-Protocol) web service.

### Overview
***
Scrren shot Messages are sent from one user to another using the **ScreenCapture** web service. They will be received by the recipient during the recipient user's next device [sync](Sync-Protocol).

### ScreenCapture: REST Request
***
Screen Capture Messages should be sent by submitted as a JSON POST request to the following secure REST URL:  
https://safe-text.us/api/ScreenCapture/. The current auth token should be sent as a custom header. Example:

POST: https://safe-text.us/api/messages/   
x-safetext-token: 1234abcdefg1234abcdefg  
```json
{ 
   "sender_id":"145",
   "recipients":["27"], 
   "group_id":"100"
}
```

Custom header fields:  
* **x-safetext-token**: Current auth token

Data fields:  
* **sender_id**: id of user who captures the screenshot .
* **recipients**: Array of user IDs (contact Keys) of recipient contacts. Currently, only one recipient is supported.
* **group_id**: id of group whose screenshot is captured. Send empty if captured in single chat
