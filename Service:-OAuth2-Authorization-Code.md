### ** WARNING: This service has been updated to use HTTP GET method. HTTP POST method has been deprecated and is only supported for a short period of time. 
### ** Client authentication is no longer required. _client_secret_ has been removed from the parameters.

_redirects the user-agent to the client redirect URI with an authorization code. The authorization code should be exchanged with an access token at the token endpoint._ 

_Kalamar as the web user interface of KorAP provides the authorization endpoint and a user authentication interface. This service requires user authentication token in the Authorization header of the request sent by Kalamar._ 



**Available in:** full version

**Method:** GET (POST is deprecated and discouraged)

**Service URL:** _root/oauth2/authorize_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP Authentication with custom authentication scheme: Api containing user credentials | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| ~~Content-Type~~  | ~~yes~~       | ~~content type of the input data~~ | ~~application/x-www-form-urlencoded~~|

<br />

**Query parameters**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| response_type   | yes       | The requested type of response. Only _code_ is supported. | String     |  code |
| client_id   | yes       | The client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |  |
| ~~client_secret~~   | ~~yes, for confidential clients~~ | ~~The client secret obtained on client registration.~~| ~~String~~     |  |
| redirect_uri   | no, if it has been registered | The callback uri where the authorization code will be sent. It must be identical to the redirect uri registered on client registration. | String     |  |
| scope   | no       | The requested authorization scopes separated by space. If not specified, default scopes are assigned. | String     | username, email  |
| state   | no, recommended | Any string value encoded in Base64 used to store specific data and/or prevent Cross-Site Request Forgery (CSRF) attacks. It will be returned unmodified and should be verified at the client side. | String     |  |

## Examples

**Request**

```
curl --verbose 
     -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     'http://localhost:8089/api/oauth2/authorize?response_type=code
      &client_id=fCBbQkA2YzIxYmY1Ng==&redirect_uri=http://example.client.com/redirect
      &scope=search&state=8lv2i7stdgp5u1'
```

**Response**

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