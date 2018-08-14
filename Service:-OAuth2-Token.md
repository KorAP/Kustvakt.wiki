_returns a JSON object containing an access token, a refresh token, the token type and the token expiration in seconds._

_This service supports authorization code grant (exchanging authorization code with an access token, see [authorization code service](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Authorization-Code)) and password grant. Password grant is only allowed for trusted clients, e.g. Kalamar._

_When an access token is expired, a client may send a refresh token request to this service. All access tokens associated with the given refresh token will be revoked. Thus, at one point of time, only one access token per refresh token may be active. The refresh token can still be used until it expires or is revoked._

**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/token_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes, for confidential clients        | Client authentication with HTTP Basic Authentication mechanism. Alternatively without Authorization header, client credentials can be specified in the request body. Client authentication is required for confidential clients.   | client credentials encoded in Base64 | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|

<br />

**Request body**

URL-encoded form parameters

| Name   | Required  | Description | Type       | Values     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| grant_type   | yes       | The OAuth2 grant type.| String     |  authorization_code, password, refresh_token |
| client_id   | yes, if not specified in the Authorization header | The client identifier.| String     | client_id given on client registration |
| client_secret   | yes, for confidential clients | The client secret. Specify _either_ in the Authorization header or the request body. Client authentication is required for confidential clients. | String     | client_secret given on client registration |

<br />

**Authorization code grant specific parameters**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- | 
| code   | yes      | An authorization code.| String     | 
| redirect_uri   | yes, if included in the authorization request       | The client redirect URI, must be the same as the one registered on client registration.| String     |

<br />

**Password grant specific parameters**

| Name   | Required  | Description | Type       | Example    |
| :----- | :-------- | :-----------| :--------- | :-------- |
| username   | yes   | username | String     |   |
| password   | yes   | password | String     |   |
| scope   | no   | The requested authorization scopes separated by space. If not specified, default scopes are assigned. | String     | search match_info |

<br />

**Refresh token grant specific parameters**

| Name   | Required  | Description | Type       | Example    |
| :----- | :-------- | :-----------| :--------- | :-------- |
| refresh_token   | yes   | username | String     |   |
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
    "refresh_token" : "hlWci75xb8atDiq3924NUSvOdtAh7Nlf9z"
    "scope": "search",
    "token_type": "Bearer",
    "expires_in": 259200
}
</pre>

## References
Hardt, D., Ed., "The OAuth 2.0 Authorization Framework", RFC 6749, October 2012.

Parecki, Aaron. "OAuth 2.0 Servers". https://www.oauth.com/