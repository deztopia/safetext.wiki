Welcome to the Safe-Text wiki!

### For Mobile App Developers: Interacting with the Safe-Text web service
***
Exchange of messages and contacts between Safe-Text mobile devices and the web service needs to follow a standard protocol, outlined here. The web service includes a secure REST API which all devices must use to [authenticate](wiki/Authentication) and [synchronize](wiki/Sync-Protocol) with.

**Settings**  
Users register on the Web Client. The mobile app can obtain and change their settings using the [Settings](wiki/Settings) web service.

**Sending Messages**  
Messages are sent from one user to another using the [Send Message](wiki/Sending-Messages) web service. They will be received by the recipient during the recipient user's next device sync.

**Sync Record Types**  
Record types supported currently by the sync protocol are listed [here](wiki/Record-Types).

**Contacts Lookup**  
Web service allowing the mobile app user to [search for users to add as contacts](wiki/Contacts-Lookup).

**Delete User**  
Web service to completely and irreversibly [remove a user](wiki/Delete-User) from Safe-Text.

**Register New User**  
Web service to [add a new user account](wiki/Register-New-User) to Safe-Text.

**Unregister Device**  
Web service to [remove a user's device](wiki/Unregister-Device) from their Safe-Text registry.

**Images**  
Web service to upload and obtain details on [images](wiki/Images) for viewing and attaching to messages.

**Subscription and Payments**  
Check if a payment card exists and create/extend a user's membership subscription with the [payments](wiki/Payments) web service.