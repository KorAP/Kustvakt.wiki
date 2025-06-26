### ** WARNING: This service has been updated to use HTTP GET method. HTTP POST method has been deprecated and will be removed in API v1.1. 
### ** Client authentication is no longer required. _client_secret_ has been removed from the parameters.

redirects the user-agent to the client redirect URI with an authorization code. The authorization code should be exchanged with an access token at the token endpoint.

Kalamar as the web user interface of KorAP provides the authorization endpoint and a user authentication interface. This service requires user authentication token in the Authorization header of the request sent by Kalamar.



**Available in:** full version

**Method:** GET (POST is deprecated and discouraged)

**Service URL:** _root/oauth2/authorize_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token of a user | 
| ~~Content-Type~~  | ~~yes~~       | ~~content type of the input data~~ | ~~application/x-www-form-urlencoded~~|

<br />

**Query parameters**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| response_type   | yes       | The requested type of response. Only _code_ is supported. | String     |  code |
| client_id   | yes       | The client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |  |
| ~~client_secret~~   | ~~yes, for confidential clients~~ | ~~The client secret obtained on client registration.~~| ~~String~~     |  |
| redirect_uri   | no, if it has been registered | The callback URI where the authorization code will be sent. It must be identical to the redirect URI registered on client registration. The URI must be encoded by using URL / Percent encoding. | String     |  |
| scope   | yes      | The requested authorization scopes separated by space. | String     | search <br/> match_info <br/> vc_info|
| state   | no, recommended | Any string value encoded in Base64 used to store specific data and/or prevent Cross-Site Request Forgery (CSRF) attacks. It will be returned unmodified and should be verified at the client side. | String     |  |

## Examples

**Request**

Request example including a ``redirect_uri``.

```
curl --verbose 
     -H 'Authorization: Bearer 4dcf8784ccfd26fac9bdb82778fe60e2' 
     'http://localhost:8089/api/v1.0/oauth2/authorize?response_type=code&client_id=fCBbQkA2YzIxYmY1Ng==&redirect_uri=http%3A%2F%2Fexample.client.com%2Fredirect
      &scope=search&state=8lv2i7stdgp5u1'
```

**Response**

A response example returning a redirect URL with an authorization code.

```
< HTTP/1.1 307 Temporary Redirect
< Date: Wed, 04 Jul 2018 14:52:05 GMT
< Location: http://example.client.com/redirect?code=e9f492cce19f78f4ccfa1bd309760250
&scope=search&state=8lv2i7stdgp5u1
< Content-Type: application/json;charset=utf-8
< Content-Length: 0
< Server: Jetty(9.4.8.v20171121)
```

## References
Hardt, D., Ed., _The OAuth 2.0 Authorization Framework_, RFC 6749, October 2012. [Online]. Available: https://tools.ietf.org/html/rfc6749

Parecki, Aaron. _OAuth 2.0 Servers_. [Online]. Available: https://www.oauth.com/