### ** WARNING: This service is experimental and may change without any notice.

_resets the client secret of a client. Reseting client secret does not revokes any tokens. Client owner and client authentication are required._

**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/client/reset_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api containing user credentials | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|

<br />

**Form Parameters**

| Name       | Required  | Description | Type       |
| :--------- | :-------- | :-----------| :--------- |
| client_id   | yes        | the client id  | String     |
| client_secret   | no, for public clients <br> yes, for confidential clients      | the client secret| String     |

## Examples

**Deregistering a public client**

<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_id=io8MvuTN3reflIaESwe5tGd'
     http://localhost:8089/api/oauth2/client/reset
</pre>

**Deregistering a confidential client**

<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_id=sJncLaW8odhQx4n63Poa&client_secret=xnKe1Z5gA7Flr29mBuY4zR'
     http://localhost:8089/api/oauth2/client/reset
</pre>


## References
Parecki, Aaron. "OAuth 2.0 Servers". https://www.oauth.com/