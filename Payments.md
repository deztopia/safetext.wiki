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

Note that the first time a subscription is created and payment made, credit card payment details are stored on file for that user via PayPal's Card Vault. Therefore, subsequent extension payments do **not** require sending card details, only the selected payment option.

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


### Process Payment: REST Request
***
This endpoint will create or extend a subscription and process the required payment. Remember that credit card details should *NOT* be sent if a card already exists for the user. If card details already exist, then new card details sent in this request will be ignored. Example with card details:

POST: https://safe-text.us/settings/processpayment/   
x-safetext-token: 1234abcdefg1234abcdefg  
```json
{ 
   "subscriptionlevel":"10-r",
   "cc_number":"378282246310005",
   "cc_cvv2":"1234",
   "cc_type":"amex",
   "cc_exp_month":"1",
   "cc_exp_year":"2018",
   "name":"John Smith"
}
```

Example when a card already exists on file for the user:

POST: https://safe-text.us/settings/processpayment/   
x-safetext-token: 1234abcdefg1234abcdefg  
```json
{ 
   "subscriptionlevel":"10-r"
}
```

Custom header fields:  
* **x-safetext-token**: Current auth token

Data fields:  
* **subscriptionlevel**: ID of the subscription level. Current IDs are:  
  **10**: 1 month, $5  
  **10-r**: monthly recurring, $5/month  
  **20**: 6 months, $16  
  **30**: 1 year, $25  
  **30-r**: 1 year recurring, $25/year  
  **40**: 2 years, $25
* **cc_number**: Card number. While app is in test mode, use PayPal test cards: http://www.paypalobjects.com/en_US/vhelp/paypalmanager_help/credit_card_numbers.htm
* **cc_cvv2**: Three- or four-digit card security CVV2 code
* **cc_type**: Card type. Accepted values are: visa, mastercard, amex, discover
* **cc_exp_month**: Card expiration month. Accepted values are integers 1 through 12
* **cc_exp_year**: Card expiration year. Accepted value is full four-digit year, i.e. 2014
* **name**: Full name of the card holder


### Process Payment: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the payment. Example:  
```json
{
   "status":"success",
   "token":"1234abcdefg1234abcdefg"
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "message":"Transaction was declined" 
     }  
}
```
**The _token_ Field**  
Note that the server’s response in this example includes the auth token that was set in the header of the request in the token field. This token may change or be cleared! The app needs to check this token and if it has changed, save the updated token for subsequent calls, discarding the previously used token. Furthermore, there may be a circumstance where the token is returned as an empty value. This should clear the device token, effectively logging the user out.
