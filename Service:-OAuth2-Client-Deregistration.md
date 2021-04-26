### ** WARNING: This service is experimental and may change without any notice.

_removes an OAuth2 Client from the registry. All access tokens, refresh tokens and authorization codes associated with the client will be revoked. Deregistration requires client-owner authentication. This service is not part of the official OAuth2 specification._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/oauth2/client/deregister/{client_id}_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api containing user credentials | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name       | Required  | Description | Type       |
| :--------- | :-------- | :-----------| :--------- |
| client_id   | yes        | the client id  | String     |

<br />

## Examples

**Deregistering a public client**

<pre>
curl --request delete
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     http://localhost:8089/api/oauth2/client/deregister/fCBbQkAxMDEyMmQwOQ==
</pre>

## References
Parecki, Aaron. _OAuth 2.0 Servers_. [Online]. Available: https://www.oauth.com/