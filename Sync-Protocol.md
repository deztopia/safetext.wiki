Exchange of messages and contacts between SafeText mobile devices and the web service needs to follow a standard protocol, outlined here. The web service includes a secure REST API which all devices must use to [authenticate](Authentication) and **synchronize** with.

### Overview
***
SafeText facilitates messaging between two users. When one user adds another user as a _contact_, messages can then be sent between the two users. The SafeText web service maintains every user's _contact list_ (the list of users added to their account as contacts), as well as every user's active messages. 

When new users are added to a contact list on the web client or messages are sent from the web client, this information needs to be sent to the appropriate users' mobile app on their device(s). Likewise, such updates that take place on the mobile app need to be sent to the web service.

Synchronization is a two-way protocol that is always initiated by the mobile app.

Synchronization begins with the mobile app sending a sync request to the web client REST server. All records* which have been added, edited, or marked for deletion **since the last sync** should be passed in this request. The server then returns a JSON response containing any records which have been added, edited, or deleted on the web client.

> _* A **record** can refer to a row in a table or an entry in memory. For example, a contact record is a row in the contacts table. A message record is a message in the device memory. [View a list of supported record types](Record-Types)_

### Mobile Device Requirements: Database
***
Each record ([view record types currently supported](Record-Types)) on the mobile device that needs to be synchronized should include three fields:

1. key (int)
2. is_updated (bool)
3. is_deleted (bool)

**key**: default 0. Each record to be synchronized will be given a Key by the web client API. If no Key exists (i.e. its value is 0), this indicated that the record needs to be created on the web client.  
**is_updated**: default 0. When a record is edited, the mobile app should set its **is_updated** column to 1. This indicates that the record needs to be updated at the web client.  
**is_deleted**: default 0. When a record is deleted, the mobile app should set its **is_deleted** column to 1 _rather_ than physically removing the row. This indicates that the record needs to be deleted at the web client. During a sync operation (see below), once the web client server's JSON response has confirmed the delete, then the mobile app can physically delete the row.

More details on how these columns are used will be described below. Below is a simplified example of the **contacts** table of the mobile app's on-device database:

> _Note that this is just an example. Design of the contacts table and the tables of other records is up to the mobile app developer._

| **key** | **name** | **is_whitelist** | **is_blocked** | **is_updated** | **is_deleted** |  
| 4 | Joe Testes | 0 | 0 | 0 | 0 |  
| 7 | Jane Doe | 0 | 0 | 0 | 1 |

In this example, the mobile app has flagged Jane Doe to be deleted as a contact, so during the next sync the mobile app should pass it in the sync request. The web service will then remove Jane as a contact for this user.

### Sync: Steps
***
Use case: A sync has been initiated on the mobile app. The high-level steps the mobile app should take are outlined here:

1. Obtain all the records which need to be sync'd (is_updated=1, is_deleted=1). Some of these records, such as contacts, may be in an on-device database. Messages should be in memory only.
2. Convert these records to JSON entries (see syntax protocols below) [List of record types](Record-Types)
3. Submit as a REST **request** to the REST URL (see below)
4. Obtain the server's JSON **response** and parse each entry as a record update. Update each returned record’s details on the device. _Note: this will automatically clear **is-updated** flags for confirmed updates at the server_
5. Lastly, physically delete any records from database or memory for records with **is-deleted** flags set in the response, since this indicates that the deletes are being confirmed at the server

> _A Note on Error Handling: error-handling is built into the protocol. Updates that aren't successful at the server will not be included in the server's response, so the **is-updated** and **is-deleted** fields of these unconfirmed records will remain unchanged on the mobile app. This will mean that these records will be re-sent in the next synch.  
Likewise, the mobile app may not properly receive the server's response after a synch. If this happens, the last response can be re-requested using the REST API as many times as is required to successfully process the response before sending any further sync requests._

### Sync: REST Request
***
**URL**  
Sync requests must be submitted to the following REST URL: https://safe-text.us/api/sync/. The token from a prior [authentication](Authentication) should be included as a custom header, _x-safetext-token_:

POST https://safe-text.us/api/sync/  
x-safetext-token: 1234asdf1234asdf  
```json
{
  "data":[{
      "table":"contacts",
      "values":{
        "key":"7",
        "name":"Jane Doe",
        "is_whitelist":"1",
        "is_blocked":"0",
        "is_updated":"1",
        "is_deleted":"0"
      }
   }]
}
```

Required data fields:  
* **data:** JSON data for all records to be sent (see below for examples)

**JSON format of the _data_ field**  
In step 2 of the sync (see the Steps section above), the mobile app must convert all records that need to be synchronized into JSON. Any number of records, or no records, can be sent in the sync request. If no records are to be sent, the data field of the request can be left empty or null.

The JSON data passed to the REST server in the request's **data** field is an array of objects. Each object in the array represents a record update. Example:

POST https://safe-text.us/api/sync/  
x-safetext-token: 1234asdf1234asdf  
```json
{
  "data":[
    {  
     "table":"contacts",  
     "values":  
       {"key":"12","name":"John Testy","is_whitelist":"1","is_blocked":"0","is_updated":"1","is_deleted":"0"}  
    },  
    {  
     "table":"contacts",  
     "values":  
       {"key":"18","name":"Bob Barker","is_whitelist":"0","is_blocked":"0","is_updated":"0","is_deleted":"1"}  
    }  
  ]  
}
```

In the above example, two **contact** records are being sent. The first is an update, adding the contact to the user's whitelist (note that **is_updated**=1). The second is a request to remove the contact from this user’s contact list (note that **is_deleted**=1).

### Sync: REST Response
***
When the REST server receives a sync request, it processes the request and returns a JSON response. A response to the previous example might look like the following:

```json
{  
   "status":"success",  
   "token":"1234asdf1234asdf",
   "data":  
      [  
         {  
           "table":"contacts",  
           "values": {  
              "key":"12",  
              "is_updated":"0"  
            }
         },
         {  
           "table":"contacts",  
              "values": {  
              "key":"18",  
              "is_deleted":"1"  
           }  
         },  
         {  
           "table":"contacts",  
           "values": {  
              "key":"25",
              "name":"Tommy Tester",  
              "is_whitelist":"0",  
              "is_blocked":"0",  
              "is_updated":"0",  
              "is_deleted":"0"  
           }  
         },  
         {  
           "table":"messages",  
           "values": {  
              "key":"1032",
              "sender":"25",
              "recipients":["87"],
              "content":"Are you there yet?",
              "image":"",  
              "is_read":"0",
              "is_important":"0",
              "is_draft":"0",
              "sent_date":"2013-06-12 12:00:00",
              "read_date":"",
              "expire_date":"2013-06-13 12:00:00",
              "is_updated":"0",  
              "is_deleted":"0"  
              "is_pull":1
           }  
         } 
      ]
    "ios_version": "1.0.81",
    "android_version": "1045",
    "update_app": 1
}  
```

In this example, the server has confirmed the first record we passed (key 12) was successfully _updated_, by resetting **is_updated** to 0 for that record.  
It has confirmed that the second record (key 18) has been _deleted_ as we requested, by echoing **is_deleted**=1 (this record and all messages can now be physically removed from the mobile device).  
Next, the server has provided a _new contact record_ with a key of 25. This contact was added using the web client or another device. The mobile app should add this as a new contact record to the user’s account on the mobile device.  
Lastly, the server has provided a _new message record_ whose recipient is the current user. The device should add this message to the user's inbox. When the message is read, it should be sync'd to the server with **is_read**=1 and **is_updated**=1.

**is_pull** key is basically placed to notify server that user has successfully synced or read the current message and you can now delete the entry from server. Whenever server found entry with **is_pull=1** on sync queue table it deletes that entry.

** "ios_version": "1.0.81"**   Defines the current version of ios app.
**"android_version": "1045" ** Defines the current version of android app.
** "update_app": "1"** We have two values , **1** is for normal update i.e user can update app from app store or user can download app later ,** 2** is for Forcefully update that means user cannot use app until app is updated from app store.


> _For more message handling recommendations, see [Message Handling](Message-Handling)._

**Handling the Response**  
So the general idea in handling the response is for the mobile app to simply iterate through each object in the **data** array, and save whichever column values it provides to the device. If **is_deleted**=1, then physically delete that record from the device.

**The _token_ Field**  
Note that the server’s response in this example includes the auth token that was set in the header of the request in the **token** field. _This token may change or be cleared!_ The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.

### Sync: Re-obtaining the Last Response (Optional)
***
To re-request the previous sync response from the server (i.e. if the response was not processed properly for some reason, such as connectivity interruption), it can easily be obtained using the following REST URL: https://safe-text.us/api/lastpull/. Example:

GET https://safe-text.us/api/lastpull/  
x-safetext-token: 1234asdf1234asdf

The response sent back will be the same as the response sent during the most recent sync for the device specified by the passed auth token.