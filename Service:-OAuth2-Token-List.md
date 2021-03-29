### ** WARNING: This service is experimental and may change without any notice.

_lists all active access or refresh tokens of a user (not revoked, not expired), except the tokens from the requesting super client. This service is not part of the general OAuth2 specification. It is intended for use within an authorization server only, and only super clients are allowed to use this service. It requires user and super client authentications. If ```client_id``` is specified, only tokens granted to that client will be listed._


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
| super_client_id   | yes       | A super client identifier obtained from [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |
| super_client_secret | yes     | A super client secret obtained from client registration.| String     |
| token_type | yes | Defines which type of tokens to be listed: access_token or refresh_token | String     |
| client_id   | no | A user client identifier. If specified, only tokens granted for this client would be listed. | String     |

## Examples

**Request**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'super_client_id=fCBbQkA2YzIxYmY1Ng==&super_client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUm&token_type=refresh_token' 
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