_returns a JSON object containing an access token, possibly a refresh token, the token type and the token expiration in seconds. A refresh token is only given for confidential clients. Both public and confidential clients may issue multiple access tokens._

_Clients can be registered using the [registration endpoint](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration). Because only trusted clients can register clients, this is usually done via Kalamar (see the settings menu)._

_This service supports:_
*  **_Authorization code grant_**

   _Authorization code grant requires an authorization code to be exchanged with an access token, see [authorization code service](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Authorization-Code)_

* **_Password grant_**

  _Password grant is only allowed for trusted/super clients, e.g. Kalamar._

_For initial user authentication, only passwort grant works, because authorization code grant requires a user authentication token  in the [authorization request](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Authorization-Code)._

_It is possible to request a new access token by using a refresh token. When an access token is expired, a client may send a request with grant type ```refresh_token``` to this service. The given refresh token and all access tokens associated with it will be revoked. Moreover, a new access token and a new refresh token will be issued._


**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/token_

## Parameters
### Header Parameters

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes, for confidential clients        | Client authentication with HTTP Basic Authentication mechanism. Alternatively without Authorization header, client credentials can be specified in the request body. Client authentication is required for confidential clients.   | client credentials encoded in Base64 | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|

<br />

### Request body

URL-encoded form parameters

| Name   | Required  | Description | Type       | Values     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| grant_type   | yes       | The OAuth2 grant type.| String     |  authorization_code, password, refresh_token |
| client_id   | yes | The client identifier.| String     | client_id given on client registration |
| client_secret   | yes, for confidential clients | The client secret. Specify _either_ in the Authorization header or the request body. Client authentication is required for confidential clients. | String     | client_secret given on client registration |

<br />

### Authorization code grant specific parameters

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- | 
| code   | yes      | An authorization code.| String     | 
| redirect_uri   | yes, if included in the authorization request       | The client redirect URI, must be the same as the one registered on client registration.| String     |

<br />

### Password grant specific parameters

| Name   | Required  | Description | Type       | Example    |
| :----- | :-------- | :-----------| :--------- | :-------- |
| username   | yes   | username | String     |   |
| password   | yes   | password | String     |   |
| scope   | no   | The requested authorization scopes separated by space. If not specified, default scopes are assigned. | String     | search match_info |

<br />

### Refresh token grant specific parameters

| Name   | Required  | Description | Type       | Example    |
| :----- | :-------- | :-----------| :--------- | :-------- |
| refresh_token   | yes   | The refresh token string. | String     |   |
| scope   | no   | The requested authorization scopes separated by space. If not specified, the scopes of the latest access token are assigned. | String     | search match_info |

## Examples

**Authorization code grant with client authentication via Authorization header**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic ZkNCYlFrQTJZekl4WW1ZMU5nPT06WjB5VHhXZm9WUF
         QzQVBta1U4bVFvYzdseUE5THZVbUpRQUR3SGhGTE5JZU9BUm9GMFQ0N2djNGhQW
         G05ZndIVg=='
     -d 'grant_type=authorization_code&client_id=fCBbQkA2YzIxYmY1Ng==
         &redirect_uri=http://example.client.com/redirect
         &code=f351f1d6e135eff23aab1839e953' 
     http://localhost:8089/api/oauth2/token
</pre>

**Password grant with client authentication via request body**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded'     
     -d 'grant_type=password&client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV
         &username=dory&password=pwd&scope=search' 
     http://localhost:8089/api/oauth2/token
</pre>

**Refresh token grant with client authentication via request body**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded'     
     -d 'grant_type=refresh_token&client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV
         &refresh_token=hlWci75xb8atDiq3924NUSvOdtAh7Nlf9z&scope=search' 
     http://localhost:8089/api/oauth2/token
</pre>

**Response**

<pre>
{
    "access_token": "4dcf8784ccfd26fac9bdb82778fe60e2",
    "refresh_token" : "hlWci75xb8atDiq3924NUSvOdtAh7Nlf9z",
    "scope": "search",
    "token_type": "Bearer",
    "expires_in": 259200
}
</pre>

## References
Hardt, D., Ed., _The OAuth 2.0 Authorization Framework_, RFC 6749, October 2012. [Online]. Available: https://tools.ietf.org/html/rfc6749

Parecki, Aaron. _OAuth 2.0 Servers_. [Online]. Available: https://www.oauth.com/