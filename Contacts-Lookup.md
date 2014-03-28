SafeText users send messages to their contacts. Every contact is another SafeText user. In order to add contacts to their contact list, the users' mobile app must be able to perform a query at the web service to retrieve records that match a search criteria. Currently, the only supported search criteria is _full name_.

### Overview
***
The Contacts web service allows the mobile app to query the server and retrieve a list of SafeText users that match search criteria. Note that users who have their "Whitelist Only" option set will not be visible in this search unless the user performing the search is added to their whitelist.

### Get Contacts: REST Request
***
Contacts can be obtained by submitting a GET request to the following secure REST URL:  
https://safe-text.us/api/contacts/. The search criteria should be passed as a query field. The current auth token should be sent as a custom header.

_Example:_  
GET: https://safe-text.us/api/contacts/   
x-safetext-token: 1234abcdefg1234abcdefg

_Examples using optional fields:_  
GET: https://safe-text.us/api/contacts?q=John+Smith  

Custom header fields:  
* **x-safetext-token**: Current auth token

Optional query fields:
* **q**: keyword(s) to search for as _full name_
* **offset**: In the case of long or paginated lists, the index of the first returned result. Default is 0.
* **limit**: Total number of results to return, beginning at offset. Default is all matches

### Get Contacts: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and matching contacts alphabetized by first, then last name. Example:  
```json
{
   "status":"success",  
   "data":  
     [
        {  
          "key":"92",
          "name":"John Doe",
          "email":"john@somesite.com",
          "phone":"111-222-3344"
        },
        {  
          "key":"45",
          "name":"John Doe",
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