## Application Registration
In this guide, you will learn to create new Application.

1. Click on the create button of OAuth Provider Client view.
2. Write application name.
![Application name](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_name.PNG)
3. Client identifier will be generated automatically.
![Client identifier](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_clilent_identifier.PNG)
4. You can write method to generate client secret automatically, for now it is manual.
![Client secret](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_clilent_secret.PNG)
5. Choose your desired application type
    * Web application resembles and computes **_Authorization Code_** grant type.
    * Mobile application resembles and computes **_Implicit_** grant type.
    * Legacy application resembles and computes **_Password_** grant type.
    * Backend application resembles and computes **_Client Credentials_** grant type.
![Application type](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_application_type.PNG)
6. Check the skip authorization Boolean in order to skip the authorization process.
![Skip Authorization](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_skip_authorization.PNG)
7. Select allowed scopes.
![Allowed scopes](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_scopes.PNG)
8. Choose token type to return. The base module only provides randomly generated tokens. Install oauth_provider_jwt module to enable JWT toke type.
![Allowed scopes](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_token_generator.PNG)
9. Input redirect urls.
![Allowed scopes](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_redirect_urls.PNG)
10. If you install oauth_provider_jwt module then JSON web token notebook page appears. Select the appropriate algorithm to generate JWT.
![Allowed scopes](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_jwt_algorithm.PNG)
11. Click on the Generate a new random hmac key button to generate the Public/Private pair.
![Allowed scopes](https://github.com/bishalgit/docs/blob/master/OAuth/application_registration_generate_keys.PNG)
