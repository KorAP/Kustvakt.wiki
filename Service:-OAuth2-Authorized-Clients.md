### ** WARNING: This service is experimental and may change without any notice.

_lists all authorized clients of a user having active refresh tokens (not revoked, not expired), except super clients. This service is not part of the general OAuth2 specification. It is intended to facilitate users revoking any suspicious and misused access or refresh tokens. Only super clients are allowed to use this service. It requires user and client authentications._

**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/client/list_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded |

<br />

**Request body** 
URL-encoded form parameters

| Name        | Required  | Description | Type       | 
| :---------- | :-------- | :-----------| :--------- | 
| client_id   | yes       | The client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |
| client_secret | yes, for confidential clients | The client secret obtained on client registration.| String     |

## Examples

**Request**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'response_type=code&client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/client/list
</pre>

**Response**
<pre>
[
    {
        "clientId": "9aHsGW6QflV13ixNpez",
        "clientName": "R statistical computing tool"
    },
    {
        "clientId": "8bIDtZnH6NvRkW2Fq",
        "clientName": "EasyPDF Exporter"
    }
]
</pre>