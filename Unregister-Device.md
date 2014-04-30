Users can remove registered devices from their Safe-Text registry using the web client. For testing purposes, devices can also be removed with the following web service.

### Overview
***
This web service will completely delete a device and its sync queue from Safe-Text.

### Unregister Device: REST Request
***
A device can be unregistered by submitting a DELETE request to the following secure REST URL:  
https://safe-text.us/api/devices/. The device's auth token should be sent as a custom header. Example:

DELETE: https://safe-text.us/api/devices/   
x-safetext-token: 1234abcdefg1234abcdefg  

Custom header fields:  
* **x-safetext-token**: Auth token of the device to be removed

### Unregister Device: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request. Example:  
```json
{
   "status":"success"  
}
```
