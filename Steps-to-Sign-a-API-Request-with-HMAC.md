## Example REST Requests
_Developers must follow these steps in order to sign the request and make a successful and authenticated request._

> This section shows the steps to sign a request with example credentials.
* <a name="client_id">access client_id: 03a01b35-b977-4e25-9003-538a9964386a</a>
* <a name="client_secret">Secret key: 457967861b296e9e4b5e006784f9219e8f6da355fdc9e28d7707b01ec58ad1d1</a>

> **Note**
>
>The example was written in Python. Please refer documentation of your programming language to find the right code.

## Example request to sign
Let us take an example API request for this tutorial:
> `eg: http://localhost/oauth2/get_tags?productId=1&responseGroup=ItemAttributes,Offers,Images&version=11-0-01`

The following is an example of getting tags request:
> http://localhost:8069/oauth2/get_tags?productId=1&responseGroup=ItemAttributes%2COffers%2CImage&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01

## Headers configuration
First of all you have to remember to attach the identifier and signature in headers, so that server can authenticate the request. Put followings key/value pair in the headers.

* Accept: application/json
* Authorization: Key &lt;&lt;base64urlsafe encoded identifier&gt;&gt;:&lt;&lt;urlsafe encoded signature&gt;&gt;
* Content-Type: application/x-www-form-urlencoded (optional for only "post" method)
* Put all the queries in params if the request method is _GET_ and body if the request method is _POST_.

## Encoding client_id with base64

You must encode client_id with urlsafe base64 encoding method

```python
base64.urlsafe_b64encode(<<byte encoded client_id>>)
```

## Steps to Sign the Example Request
1. Enter the time stamp. For this example, we'll use the UTC time 2018-06-01T13:33:02Z.
```python
import datetime
datetime.datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ')
```
> http://localhost/oauth2/get_tags?productId=1&responseGroup=ItemAttributes,Offers,Images&version=11-0-01&timestamp=2018-06-01T13:33:02Z

2. URL encode the request's comma (,) and colon (:) characters, so that they don't get misinterpreted. For more information about converting to RFC 3986 specifications, see documentation and code samples for your programming language.
```python
import urllib
params = {"client_id":"MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh", "productId":"1", "responseGroup":"ItemAttributes,Offers,Image", "version":"11-0-01", "timestamp":"2018-06-01T13:33:02Z"}
urllib.parse.urlencode(params)
```
> http://localhost/oauth2/get_tags?responseGroup=ItemAttributes%2COffers%2CImage&productId=1&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01&client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh

3. Split the parameter/value pairs and delete the ampersand characters (&). The linebreaks used in the following example follow Unix convention (ASCII 0A, "line feed" character).
```python
temp = "responseGroup=ItemAttributes%2COffers%2CImage&productId=1&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01&client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh"
listArgs = temp.split("&")
```
> ['responseGroup=ItemAttributes%2COffers%2CImage', 'productId=1', 'timestamp=2018-06-01T13%3A33%3A02Z', 'version=11-0-01', 'client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh']

4. Sort your parameter/value pairs by byte value (not alphabetically, lowercase parameters will be listed after uppercase ones).
```python
listArgs.sort()
```
> **Note**
>
> In python, sort() will sort the parameter/value pairs by byte value, lowercase parameters will be listed after uppercase ones.

> ['client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh', 'productId=1', 'responseGroup=ItemAttributes%2COffers%2CImage', 'timestamp=2018-06-01T13%3A33%3A02Z', 'version=11-0-01']

5. Rejoin the sorted parameter/value list with ampersands. The result is the canonical string that we'll sign:
```python
canonical_string = '&'.join(listArgs)
```
> client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh&productId=1&responseGroup=ItemAttributes%2COffers%2CImage&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01

6. Prepend the following three lines (with line breaks) before the canonical string:
> GET ==> method
> 
> localhost:8069
> 
> /oauth2/get_tags

> **Note**
> 
> Use "\n" to concatenate these strings and append the final result to the sorted parameter/value pair canonical string

7. The string to sign:
> GET
> 
> localhost:8069
> 
> /oauth2/get_tags
> 
> client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh&productId=1&responseGroup=ItemAttributes%2COffers%2CImage&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01

8. Calculate an RFC 2104-compliant [HMAC](https://en.wikipedia.org/wiki/HMAC) with the provided ([SHA256, SHA384, SHA512](https://en.wikipedia.org/wiki/SHA-2)) hash algorithm using the string above with [the example secret key](#client_secret). For more information about this step, see documentation and code samples for your programming language.
```python
from cryptography.hazmat.backends import default_backend
from cryptography.hazmat.primitives import hashes, hmac
import base64
import urllib

canonical_string = "GET" + "\n" + "localhost:8069" + "\n" + "/oauth2/get_tags" + "\n" + "client_id=MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh&productId=1&responseGroup=ItemAttributes%2COffers%2CImage&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01"
h = hmac.HMAC(b'457967861b296e9e4b5e006784f9219e8f6da355fdc9e28d7707b01ec58ad1d1',hashes.SHA256(), backend=default_backend())
h.update(bytes(canonical_string,'utf-8'))
digest = h.finalize()
```
> G8L06f4Jowk8J70LY55PuLxn7CxLO6bvoAFjWOvNA9s=

9. URL encode the plus (+) and equal (=) characters in the signature:
```python
signature = urllib.parse.quote_plus(base64.urlsafe_b64encode(digest).decode(encoding="utf-8"))
```
> G8L06f4Jowk8J70LY55PuLxn7CxLO6bvoAFjWOvNA9s%3D

## Final Request with headers
Add the URL encoded signature to your request, and the result is a properly-formatted signed request:
### The final request
> http://localhost:8069/oauth2/get_tags?productId=1&responseGroup=ItemAttributes%2COffers%2CImage&timestamp=2018-06-01T13%3A33%3A02Z&version=11-0-01

### With headers
1. Accept: application/json
2. Authorization: Key MDNhMDFiMzUtYjk3Ny00ZTI1LTkwMDMtNTM4YTk5NjQzODZh:G8L06f4Jowk8J70LY55PuLxn7CxLO6bvoAFjWOvNA9s%3D

## Acknowledgments
* [AWS Documentation](https://docs.aws.amazon.com/AWSECommerceService/latest/DG/rest-signature.html)
* [adam-p](https://github.com/adam-p) - [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#lists)
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
* Stackoverflow - [Creating Anchor](https://stackoverflow.com/questions/3292903/in-markdown-what-is-the-best-way-to-link-to-a-fragment-of-a-page-i-e-some-id)