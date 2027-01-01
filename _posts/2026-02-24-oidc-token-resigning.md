---
layout: post
title: "OIDC Token Resigning: Preserving IdP Access in a Custom Auth Proxy"
date: 2026-02-24
categories: System-Design
tags: OIDC
---

Have you heard of or used [OAuth2 Proxy](https://github.com/oauth2-proxy/oauth2-proxy)? We are building a similar one dedicated for our system. In a nutshell, it is a reverse proxy that provides authentication with identity providers (IdPs).

First thing first, let's understand the problem with this simplified architecture.

```mermaid
flowchart LR
    U[User] -->|Request for app| NM[Proxy]
    NM -.->|Unauthenticated| U
    NM -->|Authenticated| OCA[Client App]

    U -.->|User authenticates directly with IdP| IdP[IdP]
    NM <-.->|Proxy exchanges authorization code for ID token| IdP
```

There are several interesting topics to be considered. In this post, I share with you the considerations when working with token resigning.

## What is token resigning?

Let's start with user integration. How do users integrate with an IdP? Yep! They need to fetch the discovery endpoint.

For example, the content of our discovery endpoint `https://auth-dev.example.com/acme/.well-known/openid-configuration` as below:
```json
{
	"authorization_endpoint": "https://auth.example.com/acme/authorize",
	"claims_supported": [
		"idp",
		"sub",
		"user_id",
		"given_name",
		"family_name",
		"country",
		"locality",
		"postal_code",
		"phone_number",
		"email",
		"iss",
		"iat",
		"exp",
		"aud",
		"acr",
		"nonce",
		"auth_time"
	],
	"end_session_endpoint": "https://auth.example.com/acme/logout",
	"id_token_signing_alg_values_supported": [
		"RS256"
	],
	"issuer": "https://auth.example.com/acme",
	"jwks_uri": "https://auth.example.com/acme/keys",
	"response_modes_supported": [
		"query",
		"fragment",
		"form_post"
	],
	"response_types_supported": [
		"code",
		"code id_token",
		"code token",
		"code id_token token",
		"id_token",
		"id_token token",
		"token",
		"token id_token"
	],
	"scopes_supported": [
		"openid",
		"offline_access",
		"profile.basic",
		"profile.extended"
	],
	"subject_types_supported": [
		"pairwise"
	],
	"token_endpoint": "https://auth.example.com/acme/token",
	"token_endpoint_auth_methods_supported": [
		"client_secret_post",
		"client_secret_basic"
	],
	"userinfo_endpoint": "https://auth.example.com/acme/userinfo"
}
```

As you can see, we provide "https://auth.example.com/acme" as the issuer, and the public key can be obtained through `jwks_uri`.

The token provided to users is no longer the original one provided by an identity provider. This is called token resigning.

## Fetching UserInfo endpoint
As the token is issued by our internal issuer, this token becomes invalid when sent again to the identity provider to fetch the userinfo endpoint. Hence, we need to provide an alternative. There are some approaches:
- Key Value store with token mapping before token re-signing (similar to Nginx Plus does)
- Cache B2C userinfo response before token re-signing (similar to KeyCloak does)
- Encrypt original tokens and store client-side as HTTP cookies (similar to OpenResty does)

We went with the 3rd option but we attached the original token to the resigned token as a claim. It is clean and simple; we don't need to be coupled with HTTP cookies. 

> Hey Huong! Don't you worry about the token size?

Okay! We discuss on how to deal with the token size issue at the end of this post, but now let's review the whole process first:

```mermaid
%%{
	init: {
		"theme": "neutral"
	}
}%%

sequenceDiagram
	autonumber
	
	actor U as User
	participant C as Browser
	participant N as Proxy
	participant B as Identity Provider
	participant T as Token Issuer
	
	
	U->>N: requests protected resource
	N-->>C: sends redirect to IdP for authentication
	C->>B: requests login page
	U->>B: provides authentication and consent
	B-->>C: sends redirect with authorization_code
	C->>N: redirects for code exchange
	Note over N,T: During code exchange
	N->>B: sends authorization_code
	B-->>N: sends id_token, access_token, refresh_token
	N->>N: verifies original tokens
	N->>N: encrypts original tokens
	N->>T: resign tokens with encrypted original token as a claim
	T-->>N: resigned tokens
	N-->>C: sends redirect to original URI with resigned token
	
	Note over U,B: During userinfo request
	U->>N: gets user info with resigned ID token
	N->>N: decrypts original token claim
	N->>B: proxies request with original token
	B-->>N: user info
	N-->>U: user info
```

To get user info from IdP, we store the original IdP token in the user's token claims. During code exchange, we encrypt the token from the IdP response, then attach it to the `acme_ot` (short for "acme original token") claim in the token map before resigning. During userinfo request, we decrypt the token from the `acme_ot` claim, then proxy the request to IdP.

### Token size limit
As the token is transferred through many nodes on the internet, there might be a node that validates the size of the HTTP header. We need to ensure the size is as small as possible. Do we have a limit for token size? I found a good answer here: https://stackoverflow.com/questions/58886161/is-there-a-limit-on-the-size-and-number-of-oidc-1-0-claims. Let's say there is no specific limit because tt depends on the infrastructure. And, the technical limit could be 8k bytes.

### Other considerations
- Ensure required fields of UserInfo as it integrates with various platforms. I mentioned this point in [this journal](#link).
- No need to attach the original token to the ID token; only the Access Token is needed. Why? Because we should only support Access Token to fetch UserInfo endpoint as mentioned in the OpenID Connect spec.

References:
- https://openid.net/specs/openid-connect-core-1_0.html​
- https://openid.net/specs/openid-connect-discovery-1_0.html
- https://github.com/nginxinc/nginx-openid-connect
- https://github.com/oauth2-proxy/oauth2-proxy
