# Authenticate public API request
_This section shows the steps to authenticate the public API request sent by clients with client id and api access secret key._

> **Note**
> 
> This tutorial is for the backend developer who are creating REST API for a client.

1. Import the JWT Validator.
```python
from odoo.addons.oauth_provider_jwt.oauth2.validator import JWTOdooValidator
``` 

2. Call the authenticate_jwt method for authenticating the API request.
```python
class OAuth2ProviderController(
        http.Controller):
    @http.route(
        '/oauth2/test', type='http', auth='none', methods=['GET'])
    def test(self, access_token=None, *args, **kwargs):
        """ Returns the public key of the requested client """
        ensure_db()

        token, payload = JWTOdooValidator.authenticate_jwt(http.request.httprequest, *args, **kwargs)
        if not token:
            return self._json_response(
                data={'error': 'invalid_or_expired_token'}, status=401)

        data = {'check': 'helloworld!'}
        return self._json_response(data=data)
```
> JWTOdooValidator.authenticate_jwt(http.request.httprequest, *args, **kwargs)