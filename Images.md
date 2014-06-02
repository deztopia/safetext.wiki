Safe-Text can accommodate the sending and receiving of imagery in messages. All functionality to upload an image and obtain image details, including size and URL, is handled by the Images web service. Images, like messages, have an expiration and are removed from the server within 24 hours.

### Overview
***
Images are sent to Safe-Text by issuing a POST upload to the Images web service. Images are automatically scrubbed of location information by the server and resized/cropped as newly generated thumbnails. On success, details are passed back in the response including the _image key_ and the URLs of the thumbnails. The image key then can be attached to a message using the [Send Message](Sending-Messages) web service by including the image key in the send message request.

To display an image using the image key, you may issue a GET request to the Images web service, and provide the image key. The web service will return the thumbnail URLs in the response.

> _From the perspective of the user, message send and image upload can be accomplished as separate actions or in a single step. To combine into a single visible step, do the following when a user submits: make the upload call first, retrieve the new image key, then make the [send message](Sending-Messages) call with the image key specified in the message details._

### Upload Image: REST Request
***
Image uploads should be submitted as a multipart/form-data POST to the following secure REST URL:  
https://safe-text.us/api/images/. A Safe-Text token should be sent as a custom header.

POST: https://safe-text.us/api/images/   
x-safetext-token: 1234abcdefg1234abcdefg    
image=uploaded image file

Custom header fields:  
* **x-safetext-token**: Safe-Text authentication token identifying the user

Data fields:  
* **image**: Form field containing the image being uploaded. Only one image can be uploaded at a time.

### Upload Image: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request, the image key, number of minutes until the image is deleted, and the newly generated image thumbnail URLs. Example:  
```json
{
   "status":"success",  
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "key":"dhw83hwsff8wjanfye739",
       "large":"https://safe-text.us/assets/images/users/213/hdauuhu2jke2378wfj4r289wefhkj23.jpg",
       "medium":"https://safe-text.us/assets/images/users/213/dhgwjhw823723jhjhqwe83.jpg",
       "small":"https://safe-text.us/assets/images/users/213/879832389hgwe23482jlmvbb.jpg",
       "deletes_in":"3920"
     }  
}
```

> _Image sizes: **large** thumb has a maximum width of 600px. **medium** thumb has a maximum width of 300px. **small** thumb has a maximum width of 150px. Actual size will depend on the size of the uploaded source image._

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",  
   "data":  
     {  
       "message":"Not a valid image file" 
     }  
}
```

### Image Details: REST Request
***
To obtain the image details given a image key, issue a GET query to the images endpoint, passing the image key and a valid auth token in the header. Example:

GET: https://safe-text.us/api/images?image=dhw83hwsff8wjanfye739  
x-safetext-token: 1234abcdefg1234abcdefg

Custom header fields:  
* **x-safetext-token**: Safe-Text authentication token identifying the user

Data fields:  
* **image**: Safe-Text image key

### Image Details: REST Response
***
The REST server will return a JSON response using the [JSend Protocol](http://labs.omniti.com/labs/jsend), containing the status of the request, the image key, number of minutes until the image is deleted, and the image thumbnail URLs. Example:  
```json
{
   "status":"success",  
   "token":"1234abcdefg1234abcdefg",  
   "data":  
     {  
       "key":"dhw83hwsff8wjanfye739",
       "large":"https://safe-text.us/assets/images/users/213/hdauuhu2jke2378wfj4r289wefhkj23.jpg",
       "medium":"https://safe-text.us/assets/images/users/213/dhgwjhw823723jhjhqwe83.jpg",
       "small":"https://safe-text.us/assets/images/users/213/879832389hgwe23482jlmvbb.jpg",
       "deletes_in":"3920"
     }  
}
```

If there was an error, an error message will be returned. Example:  
```json
{
   "status":"fail",  
   "data":  
     {  
       "message":"Invalid image token. That image may have already expired." 
     }  
}
```