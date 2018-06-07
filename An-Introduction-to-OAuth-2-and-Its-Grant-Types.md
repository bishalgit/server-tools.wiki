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

`http:localhost/oauth/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=CALLBACK_URL&scope=1
`

Here is an explanation of the link components:

* **http://localhost/oauth/authorize**: the API authorization endpoint
* **client_id**=**_client_id_**: the application's _client ID_ (how the API identifies the application)
* **redirect_uri**=**_CALLBACK_URL_**: where the service redirects the user-agent after an authorization code is granted
* **response_type**=**_code_**: specifies that your application is requesting an authorization code grant
* **scope**=**_read_**: specifies the level of access that the application is requesting

### Step 2: User Authorizes Application
When the user clicks the link, they must first log in to the service, to authenticate their identity (unless they are already logged in). Then they will be prompted by the service to authorize or deny the application access to their account. Here is an example authorize application prompt:
![Authorize Resources](https://github.com/bishalgit/docs/blob/master/OAuth/permission_authorize_deny.png)