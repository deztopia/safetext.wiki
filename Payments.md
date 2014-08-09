These endpoints provide a way to create/extend Safe-Text subscriptions, including processing of payments via PayPal's API integration.

### Overview
***
Safe-Text uses a subscription-based membership model, which provides subscription levels on a one-time (with unlimited extensions) or an auto-recurring basis. Subscriptions are created when the initial payment is made, and the user can select from these options:  
* 1 month, $5
* monthly recurring, $5/month
* 6 months, $16
* 1 year, $25
* 1 year recurring, $25/year
* 2 years, $25

Note that the first time a subscription is created and payment made, credit card payment details are stored on file for that user via PayPal's Card Vault. Therefore, subsequent extension payments do **not** require sending card details, only the payment options.

The user should be provided a form similar to the Web Client's payment form at https://safe-text.us/settings/subscribe. Note that this form will NOT request card details if a payment card already exists on file for the user.

Use the **paymentcard** endpoint to determine if a user already has a credit card on file. Use the **processpayment** endpoint to create or extend a membership subscription.


### Checking If A Payment Card Already Exists: REST Request
***
This endpoint enables a check as to whether or not a payment card already exists on file for the user.

GET: https://safe-text.us/settings/paymentcard   
x-safetext-token: 1234abcdefg1234abcdefg

Custom header fields:  
* **x-safetext-token**: Current auth token

### Checking If A Payment Card Already Exists: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request and the card details, if a stored payment card exists. Example:  
```json
{
    "token": "2eff7412e52c07a03bb41eb18e02d249",
    "status": "success",
    "data": {
        "lastfour": "0331",
        "type": "visa",
        "expire_month": "1",
        "expire_year": "2016"
    }
}
```

If a card does not exist for the user, an empty array will be returned. Example:
```json
{
    "token": "2eff7412e52c07a03bb41eb18e02d249",
    "status": "success",
    "data": []
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "message":"That auth token is not valid" 
     }  
}
```
**The _token_ Field**  
Note that the server’s response in this example includes the auth token that was set in the header of the request in the token field. This token may change or be cleared! The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.

