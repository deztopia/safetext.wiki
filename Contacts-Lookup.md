SafeText users send messages to their contacts. Every contact is another SafeText user. In order to add contacts to their contact list, the users' mobile app must be able to perform a query at the web service to retrieve records that match a search criteria. Currently, the only supported search criteria are _full name_ **OR** _user id_ **OR** _username_.

### Overview
***
The Contacts web service allows the mobile app to query the server and retrieve a list of SafeText users that match search criteria. Note that users who have their "Whitelist Only" option set will not be visible in this search unless the user performing the search is added to their whitelist.

### Get Contacts: REST Request
***
Contacts can be obtained by submitting a GET request to the following secure REST URL:  
https://safe-text.us/api/contacts/. The search criteria should be passed as a query field. The current auth token should be sent as a custom header.

_Example searching by name:_  
GET: https://safe-text.us/api/contacts?q=John+Smith  
x-safetext-token: 1234abcdefg1234abcdefg

_Example searching by user ID:_  
GET: https://safe-text.us/api/contacts?q=12  
x-safetext-token: 1234abcdefg1234abcdefg

_Example searching by username:_  
GET: https://safe-text.us/api/contacts?q=johnnyrocketz  
x-safetext-token: 1234abcdefg1234abcdefg

Custom header fields:  
* **x-safetext-token**: Current auth token

Query fields:  
* **q**: keyword(s) to search for as _full name_ **OR** _user ID_ **OR** _username_
* **offset**: In the case of long or paginated lists, the index of the first returned result. Default is 0.
* **limit**: Total number of results to return, beginning at offset. Default is all matches

### Get Contacts: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and matching contacts alphabetized by first, then last name. Example:  
```json
{
   "status":"success",
   "token":"1234abcdefg1234abcdefg",
   "data":  
     [
        {  
          "key":"92",
          "name":"John Smith",
          "email":"john@somesite.com",
          "phone":"111-222-3344"
        },
        {  
          "key":"45",
          "name":"John smith",
          "email":"john@test.com",
          "phone":"333-112-1234"
        },
     ]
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

**The _token_ Field**  
Note that the server’s response in this example includes the auth token that was set in the header of the request in the token field. This token may change or be cleared! The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.