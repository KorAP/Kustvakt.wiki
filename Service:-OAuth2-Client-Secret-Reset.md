### ** WARNING: This service is experimental and may change without any notice.

_resets the client secret of a client. The current client secret will be replaced with a new one. Reseting client secret does not revokes any tokens. Client owner and client authentication are required. This service is not part of the official OAuth2 specification._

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

**Request**

<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_id=JHesAWwPfR35OX3uwUmODA&client_secret=Wa3flJ_GDzeQJ_8MGDRo-g' 
     http://localhost:8089/api/v1.0/oauth2/client/reset

</pre>

**Response**
<pre>
{
    "client_id": "JHesAWwPfR35OX3uwUmODA",
    "client_secret": "xHMmsYZh24RVH2biVPYcmQ"
}
</pre>


## References
Hardt, D., Ed., _The OAuth 2.0 Authorization Framework_, RFC 6749, October 2012. [Online]. Available: https://tools.ietf.org/html/rfc6749

Parecki, Aaron. _OAuth 2.0 Servers_. [Online]. Available: https://www.oauth.com/