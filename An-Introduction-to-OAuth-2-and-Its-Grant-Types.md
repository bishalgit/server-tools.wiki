## Introduction
The [OAuth 2.0 specification](http://tools.ietf.org/html/rfc6749) is an authorization framework that enables applications to obtain limited access to user accounts on an HTTP service, such as Facebook, Twitter, and GitHub. It works by delegating user authentication to the service that hosts the user account, and authorizing third-party applications to access the user's resources. OAuth 2 provides authorization flows for web, desktop, and mobile applications.

This informational tutorial is geared towards application developers, and provides an overview of OAuth 2 roles, authorization grant types, use cases, and flows.

The specification describes five grants for acquiring an access token:
* Authorization code grant
* Implicit grant
* Resource owner credentials grant
* Client credentials grant
* Refresh token grant

We will discuss about these grants in-depth later. First let's get started with OAuth Roles!

## OAuth Roles
OAuth defines four roles:
* Resource Owner
* Client
* Resource Server
* Authorization Server

Let's detail each role in the following subsections.

### Resource Owner: User
The resource owner is the user who authorizes an application to access their protected resources. The application's access to the user's account is limited to the "scope" of the authorization granted (e.g. read or write access). When the resource owner is a person, it is referred to as an end-user.

### Resource / Authorization Server: API
The resource server hosts the protected resources, capable of accepting and responding to protected resource requests using access tokens.

The authorization server verifies the identity of the user then issues access tokens to the application.

From an application developer's point of view, a service's API fulfills both the resource and authorization server roles. We will refer to both of these roles combined, as the Service or API role.

### Client: Application
The client is the application that wants to access the protected resources on behalf of the resource owner. Before it may do so, it must be authorized by the user, and the authorization must be validated by the API.

The term client does not imply any particular implementation characteristics (e.g. whether the application executes on a server, a desktop, or other devices).

## Abstract Protocol Flow
With an idea of what the OAuth roles are, let's look at a diagram of how they generally interact with each other:

![OAuth_abstract_flow](https://github.com/bishalgit/docs/blob/master/OAuth/abstract_flow.png)

Here is a more detailed explanation of the steps in the diagram:

1. The application requests authorization to access service resources from the user
2. If the user authorized the request, the application receives an authorization grant
3. The application requests an access token from the authorization server (API) by presenting authentication of its own identity, and the authorization grant
4. If the application identity is authenticated and the authorization grant is valid, the authorization server (API) issues an access token to the application. Authorization is complete.
5. The application requests the resource from the resource server (API) and presents the access token for authentication
If the access token is valid, the resource server (API) serves the resource to the application

The actual flow of this process will differ depending on the authorization grant type in use, but this is the general idea. We will explore different grant types in a later section.

## Application Registration
Before using OAuth with your application, you must register your application with the service. This is done through a registration form in the "developer" or "API" portion of the service's website, where you will provide the following information (and probably details about your application):

* Application Name
* Application Website
* Redirect URI or Callback URL

The redirect URI is where the service will redirect the user after they authorize (or deny) your application, and therefore the part of your application that will handle authorization codes or access tokens.

## Client ID and Client Secret
Once your application is registered, the service will issue "client credentials" in the form of a client identifier and a client secret. The Client ID is a publicly exposed string that is used by the service API to identify the application, and is also used to build authorization URLs that are presented to users. The Client Secret is used to authenticate the identity of the application to the service API when the application requests to access a user's account, and must be kept private between the application and the API.

> Follow a step by step guide [Application Registration guide](Application-Registration) to register an application.
>
> Follow a step by step guide [Creating Scopes](Creating-Scopes)

## Authorization Grant
In the Abstract Protocol Flow above, the first four steps cover obtaining an authorization grant and access token. The authorization grant type depends on the method used by the application to request authorization, and the grant types supported by the API. OAuth 2 defines four grant types, each of which is useful in different cases:
* Authorization Code: used with server-side Applications
* Implicit: used with Mobile Apps or Web Applications (applications that run on the user's device)
* Resource Owner Password Credentials: used with trusted Applications, such as those owned by the service itself
* Client Credentials: used with Applications API access

Now we will describe grant types in more detail, their use cases and flows, in the following sections.

## Grant Type: Authorization Code
The authorization code grant type is the most commonly used because it is optimized for server-side applications, where source code is not publicly exposed, and Client Secret confidentiality can be maintained. This is a redirection-based flow, which means that the application must be capable of interacting with the user-agent (i.e. the user's web browser) and receiving API authorization codes that are routed through the user-agent.

Now we will describe the authorization code flow:
![Authorization Code Flow](https://github.com/bishalgit/docs/blob/master/OAuth/auth_code_flow.png)

### Step 1: Authorization Code Link
First, the user is given an authorization code link that looks like the following:

`http://localhost/oauth/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=CALLBACK_URL&scope=1`

Here is an explanation of the link components:

* **http://localhost/oauth2/authorize**: the API authorization endpoint
* **client_id**=**_client_id_**: the application's _client ID_ (how the API identifies the application)
* **redirect_uri**=**_CALLBACK_URL_**: where the service redirects the user-agent after an authorization code is granted
* **response_type**=**_code_**: specifies that your application is requesting an authorization code grant
* **scope**=**_read_**: specifies the level of access that the application is requesting

### Step 2: User Authorizes Application
When the user clicks the link, they must first log in to the service, to authenticate their identity (unless they are already logged in). Then they will be prompted by the service to authorize or deny the application access to their account. Here is an example authorize application prompt:
![Authorize Resources](https://github.com/bishalgit/docs/blob/master/OAuth/permission_authorize_deny.PNG)

### Step 3: Application Receives Authorization Code
If the user clicks "Authorize", the service redirects the user-agent to the application redirect URI, which was specified during the client registration, along with an authorization code. The redirect would look something like this (assuming the application is "localhost.com"):
`https://localhost.com/callback?code=AUTHORIZATION_CODE`

### Step 4: Application Requests Access Token
The application requests an access token from the API, by passing the authorization code along with authentication details, including the client secret, to the API token endpoint. Here is an example POST request to token endpoint:
`http://localhost/oauth2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&grant_type=authorization_code&code=AUTHORIZATION_CODE&redirect_uri=CALLBACK_URL`

### Step 5: Application Receives Access Token
If the authorization is valid, the API will send a response containing the access token (and optionally, a refresh token) to the application. The entire response will look something like this:

`{"access_token":"ACCESS_TOKEN","token_type":"bearer","expires_in":2592000,"refresh_token":"REFRESH_TOKEN","scope":"read","user_id":100101}`

Now the application is authorized! It may use the token to access the user's account via the service API, limited to the scope of access, until the token expires or is revoked. If a refresh token was issued, it may be used to request new access tokens if the original token has expired.

## Grant Type: Implicit
The implicit grant type is used for mobile apps and web applications (i.e. applications that run in a web browser), where the client secret confidentiality is not guaranteed. The implicit grant type is also a redirection-based flow but the access token is given to the user-agent to forward to the application, so it may be exposed to the user and other applications on the user's device. Also, this flow does not authenticate the identity of the application, and relies on the redirect URI (that was registered with the service) to serve this purpose.

The implicit grant type does not support refresh tokens.

The implicit grant flow basically works as follows: the user is asked to authorize the application, then the authorization server passes the access token back to the user-agent, which passes it to the application. If you are curious about the details, read on.

![Impicit Flow](https://github.com/bishalgit/docs/blob/master/OAuth/implicit_flow.png)

### Step 1: Implicit Authorization Link
With the implicit grant type, the user is presented with an authorization link, that requests a token from the API. This link looks just like the authorization code link, except it is requesting a token instead of a code (note the response type "token"):

`http://localhost/oauth2/authorize?response_type=token&client_id=CLIENT_ID&redirect_uri=CALLBACK_URL&scope=1`

### Step 2: User Authorizes Application
When the user clicks the link, they must first log in to the service, to authenticate their identity (unless they are already logged in). Then they will be prompted by the service to authorize or deny the application access to their account. Here is an example authorize application prompt:
![Authorize Resources](https://github.com/bishalgit/docs/blob/master/OAuth/permission_authorize_deny.PNG)

### Step 3: User-agent Receives Access Token with Redirect URI
If the user clicks "Authorize", the service redirects the user-agent to the application redirect URI, and includes a URI fragment containing the access token. It would look something like this:

`https://localhost.com/callback#token=ACCESS_TOKEN`

### Step 4: User-agent Follows the Redirect URI
The user-agent follows the redirect URI but retains the access token.

### Step 5: Application Sends Access Token Extraction Script
The application returns a webpage that contains a script that can extract the access token from the full redirect URI that the user-agent has retained.

### Step 6: Access Token Passed to Application
The user-agent executes the provided script and passes the extracted access token to the application.

Now the application is authorized! It may use the token to access the user's account via the service API, limited to the scope of access, until the token expires or is revoked.

## Grant Type: Resource Owner Password Credentials
With the resource owner password credentials grant type, the user provides their service credentials (username and password) directly to the application, which uses the credentials to obtain an access token from the service. This grant type should only be enabled on the authorization server if other flows are not viable. Also, it should only be used if the application is trusted by the user (e.g. it is owned by the service, or the user's desktop OS).

### Password Credentials Flow
After the user gives their credentials to the application, the application will then request an access token from the authorization server. The POST request might look something like this:

`http://localhost/oauth2/token?grant_type=password&username=USERNAME&password=PASSWORD&client_id=CLIENT_ID`

If the user credentials check out, the authorization server returns an access token to the application. Now the application is authorized!

## Grant Type: Client Credentials
The client credentials grant type provides an application a way to access its own service account. Examples of when this might be useful include if an application wants to update its registered description or redirect URI, or access other data stored in its service account via the API.

### Client Credentials Flow
The application requests an access token by sending its credentials, its client ID and client secret, to the authorization server. An example POST request might look like the following:

`http://localhost/oauth2/token?grant_type=client_credentials&client_id=CLIENT_ID&client_secret=CLIENT_SECRET`

If the application credentials check out, the authorization server returns an access token to the application. Now the application is authorized to use its own account!

> **Note**
> 
> OAuth Provider module does not currently support the client credentials grant type.

## Example Access Token Usage
Once the application has an access token, it may use the token to access the user's account via the API, limited to the scope of access, until the token expires or is revoked.

Here is an example of an API request, using curl. Note that it includes the access token:

```
curl -X POST -H "Authorization: Bearer ACCESS_TOKEN""http://localhost/api/v1/$OBJECT" 
```

Assuming the access token is valid, the API will process the request according to its API specifications. If the access token is expired or otherwise invalid, the API will return an "invalid_or_expired_token" error.

## Refresh Token Flow
After an access token expires, using it to make a request from the API will result in an "Invalid Token Error". At this point, if a refresh token was included when the original access token was issued, it can be used to request a fresh access token from the authorization server.

Here is an example POST request, using a refresh token to obtain a new access token:

```
https://localhost/oauth2/token?grant_type=refresh_token&client_id=CLIENT_ID&client_secret=CLIENT_SECRET&refresh_token=REFRESH_TOKEN
```

## Conclusion
That concludes this OAuth 2 guide. You should now have a good idea of how OAuth 2 works, and when a particular authorization flow should be used.