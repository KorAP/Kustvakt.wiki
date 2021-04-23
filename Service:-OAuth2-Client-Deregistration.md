### ** WARNING: This service is experimental and may change without any notice.

_removes an OAuth2 Client from the registry. Moreover, all access tokens, refresh tokens and authorization codes associated with the client are revoked. Deregistration requires client-owner authentication and additionally the client itself to authenticate for confidential clients. This service is not part of the official OAuth2 specification._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/oauth2/client/deregister/{client_id}_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api containing user credentials | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | no, for public clients <br> yes, for confidential clients       | content type of the input data | application/x-www-form-urlencoded|

<br />

**Path Parameter**

| Name       | Required  | Description | Type       |
| :--------- | :-------- | :-----------| :--------- |
| client_id   | yes        | the client id  | String     |

<br />

**Form parameters** 

| Name   | Required  | Description | Type       |
| :----- | :-------- | :-----------| :--------- |
| client_secret   | no, for public clients <br> yes, for confidential clients      | the client secret| String     |

## Examples

**Deregistering a public client**

<pre>
curl --request delete
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     http://localhost:8089/api/oauth2/client/deregister/fCBbQkAxMDEyMmQwOQ==
</pre>

**Deregistering a confidential client**
<pre>
curl --request delete 
     -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_secret=peLLQIPj9oSkCMrL2EdJA4UjAZmZSUxlwtW3QprIv4JYvy3plQx8M
         AM60KSSQ84T'     
     http://localhost:8089/api/oauth2/client/deregister/fCBbQkA3NmNlYWFkMw==  
</pre>

## References
Hardt, D., Ed., _The OAuth 2.0 Authorization Framework_, RFC 6749, October 2012. [Online]. Available: https://tools.ietf.org/html/rfc6749

Parecki, Aaron. _OAuth 2.0 Servers_. [Online]. Available: https://www.oauth.com/