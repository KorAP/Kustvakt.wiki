### ** WARNING: This service is experimental and may change without any notice.

_lists all active refresh tokens of a user (not revoked, not expired), except the refresh tokens from the requesting super client. This service is not part of the general OAuth2 specification. It is intended for use within authorization server only. Only super clients are allowed to use this service. It requires user and super client authentications._

**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/token/list_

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
| client_id   | yes       | The super client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |
| client_secret | yes, for confidential clients | The super client secret obtained on client registration.| String     |

## Examples

**Request**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'client_id=fCBbQkA2YzIxYmY1Ng==&client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/token/list
</pre>

**Response**
<pre>
[
    {
        "token": "E1zpVmVl9Vbq3zBHo3EkMA",
        "createdDate": "2019-11-21T10:58:44.277+01:00[Europe/Berlin]",
        "expiryDate": "2020-02-19T10:58:44.277+01:00[Europe/Berlin]",
        "userAuthenticationTime": "2019-11-21T10:58:44.201+01:00[Europe/Berlin]",
        "scopes": [
            "match_info",
            "search"
        ],
        "clientId": "8bIDtZnH6NvRkW2Fq",
        "clientName": "EasyPDF Exporter",
        "clientDescription": "EasyPDF is a tool for exporting data to PDF.",
        "clientUrl": "https://www.easypdf.org/"
    },
    {
        "token": "YwwpQj0vGRaVfV2-oI7huA",
        "createdDate": "2019-11-21T10:58:44.375+01:00[Europe/Berlin]",
        "expiryDate": "2020-02-19T10:58:44.375+01:00[Europe/Berlin]",
        "userAuthenticationTime": "2019-11-21T10:58:44.329+01:00[Europe/Berlin]",
        "scopes": [
            "match_info",
            "search"
        ],
        "clientId": "9aHsGW6QflV13ixNpez",
        "clientName": "R statistical computing tool",
        "clientDescription": "R is a free software environment for statistical 
         computing and graphics.",
        "clientUrl": "https://www.r-project.org/"
    }
]
</pre>