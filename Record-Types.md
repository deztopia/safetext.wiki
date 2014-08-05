[Synchronization](Sync-Protocol) between web client and mobile devices is currently supported for the following record types. The REST API will accept the listed fields, and the REST response will send the listed fields (fields not listed here will be ignored). Fields are sent using JSON.

>_**All** fields must be passed when a record is sync'd. In other words, if a Contact is sent to the server, it should include values for all of: key, name, phone, email, is_whitelist, is_blocked, is_updated, AND is_deleted._

### Contacts
***
Table name: _contacts_  
A user added as a contact in another user's contact list. Accepted data fields:

* **key:** User ID of this contact. Remember that every contact is another user.
* **name:** Name of the contact. This can be changed so that users can optionally create aliases for their contacts
* **phone:** Phone number of this contact
* **email:** Email of this contact
* **is_whitelist:** Is this contact added to the user's whitelist? Accepted values: 0, 1
* **is_blocked:** Is this contact blocked from sending messages to this user? Accepted values: 0, 1
* **is_updated:** Has this record been updated, requiring a server sync? Accepted values: 0, 1
* **is_deleted:** Has this record been flagged to be removed from this user's contact list? Accepted values: 0, 1

### Messages
***
Table name: _messages_  
Describes a message sent from one user to another. Accepted data fields:

> _Note: messages are sent using the [send message](Sending-Messages) web service. They are updated and received using the [sync](Sync-Protocol) web service._

* **key:** API key for this message (message UID)
* **sender:** Sender's user ID (contact key)
* **recipients:** Array of recipient user IDs (contact keys). Currently, only one is supported. i.e.: ["87"]
* **content:** Text body of the message
* **image:** Image token of an image attached to this message. Obtained by sending an image file to the [Images](Images) web service.
* **is_read:** Has this message been read? Accepted values: 0, 1
* **is_important:** Is this message flagged as important? Accepted values: 0, 1
* **is_draft:** Is this message a draft? Accepted values: 0, 1. Drafts should be listed in the user's _Drafts_ folder, are not sent to the recipient, and do not expire.
* **sent_date:** Date and time this message was sent, formatted YYYY-MM-DD HH:MM:SS
* **read_date:** Date and time of this message was read, formatted YYYY-MM-DD HH:MM:SS
* **expire_date:** Date and time this message will expire on the server, formatted YYYY-MM-DD HH:MM:SS. Messages past this date should be deleted on the device. There is no need to send the delete update to the server in a sync, since the server will already have deleted the message.
* **is_updated:** Has this record been updated, requiring a server sync? Accepted values: 0, 1
* **is_deleted:** Has this record been flagged for deletion by the recipient or sender? Accepted values: 0, 1

> _After a message has been sent, the message **sender** will be allowed to update is_important and is_draft fields only. **Recipients** will be allowed to update is_read only. (is_updated must also be set to '1' for any update to be processed on either side)_