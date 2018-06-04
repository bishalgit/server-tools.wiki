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
![OAuth_abstract_flow](https://drive.google.com/open?id=1uynBQIJU3hsHIV2vT3qQl8vpGMKKHoKU)