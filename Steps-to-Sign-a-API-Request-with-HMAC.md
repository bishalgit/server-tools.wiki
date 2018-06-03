# Example REST Requests
_Developers must follow these steps in order to sign the request and make a successful and authenticated request._

> This section shows the steps to sign a request with example credentials.
* access client_id: 03a01b35-b977-4e25-9003-538a9964386a
* Secret key: 457967861b296e9e4b5e006784f9219e8f6da355fdc9e28d7707b01ec58ad1d1

> **Note**
>
>The example was written in Python. Please refer documentation of your programming language to find the right code.

## Example request to sign
Let us take an example API request for this tutorial:
> `eg: http://localhost/oauth2/get_tags?productId=1&responseGroup=ItemAttributes,Offers,Images&version=11-0-01`

The following is an example of getting tags request:
```
http://localhost:8069/oauth2/get_tags?productId=1
&resposeGroup=ItemAttributes%2COffers%2CImage
&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01
```

## Headers configuration
First of all you have to remember to attach the identifier and signature in headers, so that server can authenticate the request. Put followings key/value pair in the headers.

* Accept: application/json
* Authorization: Key &lt;&lt;base64urlsafe encoded identifier&gt;&gt;:&lt;&lt;urlsafe encoded signature&gt;&gt;
* Content-Type: application/x-www-form-urlencoded (optional for only "post" method)
* Put all the queries in params if the request method is _GET_ and body if the request method is _POST_.

## Encoding client_id with base64

You must encode client_id with urlsafe base64 encoding method

`base64.urlsafe_b64encode(<<client_id>>)`

## Steps to Sign the Example Request
1. Enter the time stamp. For this example, we'll use the UTC time 2018-06-01T13:33:02Z
```
import datetime
datetime.datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ')
```
> http://localhost/oauth2/get_tags?productId=1&responseGroup=ItemAttributes,Offers,Images&version=11-0-01&timestamp=2018-06-01T13:33:02Z
2. URL encode the request's comma (,) and colon (:) characters, so that they don't get misinterpreted. For more information about converting to RFC 3986 specifications, see documentation and code samples for your programming language.
```
import urllib
params = {"client_id":"MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh", "productId":"1", "resposeGroup":"ItemAttributes,Offers,Image", "version":"11-0-01", "timestamp":"2018-06-01T13:33:02Z"}
urllib.parse.urlencode(params)
```
> http://localhost/oauth2/get_tags?resposeGroup=ItemAttributes%2COffers%2CImage&productId=1&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01&client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh