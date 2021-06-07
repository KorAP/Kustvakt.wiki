### ** WARNING: This service is experimental and may change without any notice.

_lists all clients registered by a user for client management. If ```authorized_only``` parameter is set ```true```, lists all authorized clients of a user having active refresh tokens (not revoked, not expired), except the requesting super clients. The list is intended to facilitate users revoking any suspicious and misused access or refresh tokens. This service is not part of the general OAuth2 specification. Only super clients are allowed to use this service. It requires user and super client authentications._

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
| client_id   | yes       | A super client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |
| client_secret | yes, for confidential clients | A super client secret obtained on client registration.| String     |
| authorized_only | no, default:false | Determines if only user-authorized clients should be listed, instead of all user-registered clients | Boolean     |


## Examples

**Request**

List all clients registered by an authenticated user
<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/client/list
</pre>

List all clients authorized by an authenticated user

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'authorized_only=true&client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/client/list
</pre>


**Response**
<pre>
[
    {
        "client_id": "9aHsGW6QflV13ixNpez",
        "client_name": "R statistical computing tool",
        "client_description": "R is a free software environment for statistical computing and graphics.",
        "client_url": "https://www.r-project.org/",
        "registered_by":"dory",
        "client_type":"PUBLIC"
    },
    {
        "client_id": "8bIDtZnH6NvRkW2Fq",
        "client_name": "EasyPDF Exporter",
        "client_description": "EasyPDF is a tool for exporting data to PDF.",
        "client_url": "https://www.easypdf.org/",
        "registered_by":"dory",
        "client_type":"PUBLIC"
    }
]
</pre>