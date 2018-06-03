# Steps to Sign the Example Request
_Developers must follow these steps in order to sign the request and make a successful and authenticated request._
## Example request to sign
Let us take an example API request for this tutorial:

> `eg: http://localhost/oauth2/get_tags?productId=1&responseGroup=ItemAttributes,Offers,Images&version=11-0-01`

## Headers configuration
First of all you have to remember to attach the identifier and signature in headers, so that server can authenticate the request. Put followings key/value pair in the headers.

* Accept: application/json
* Authorization: Key <<base64urlsafe encoded identifier>>:<<urlsafe encoded signature>>

