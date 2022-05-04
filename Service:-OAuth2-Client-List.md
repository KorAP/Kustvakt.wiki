### ** WARNING: This service is experimental and may change without any notice.

_lists all clients registered by a user for client management._ 

_This service is not part of the general OAuth2 specification. Only super clients are allowed to use this service. It requires user and super client authentications._ 

_If ```authorized_only``` parameter is set ```true```, lists all authorized clients of a user having active refresh tokens (not revoked, not expired), except the requesting super clients. The list is intended to facilitate users revoking any suspicious and misused access or refresh tokens._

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
| super_client_id   | yes       | A super client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration).| String     |
| super_client_secret | yes, for confidential clients | A super client secret obtained on client registration.| String     |
| authorized_only | no, default:false | Determines if only user-authorized clients should be listed, instead of all user-registered clients | Boolean     |


## Examples

**Request**

List all clients registered by an authenticated user
<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'super_client_id=fCBbQkA2YzIxYmY1Ng==&super_client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/client/list
</pre>

List all clients authorized by an authenticated user

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'authorized_only=true&super_client_id=fCBbQkA2YzIxYmY1Ng==&super_client_secret=
         Z0yTxWfoVPT3APmkU8mQoc7lyA9LvUmJQADwHhFLNIeOARoF0T47gc4hPXm9fwHV' 
     http://localhost:8089/api/v1.0/oauth2/client/list
</pre>


**Response**
<pre>
[
    {
        "permitted": true,
        "super": false,
        "client_id": "MfJMHP77FrM4pbN46rtHdM",
        "client_name": "Confidential client",
        "client_type": "CONFIDENTIAL",
        "client_description": "This is a confidential test client.",
        "client_url": "http://example.client.com",
        "client_redirect_uri": "https://example.client.com/redirect",
        "registration_date": "2022-05-04T13:04:34.415+02:00[Europe/Berlin]",
        "registered_by": "username",
        "refresh_token_expiry": 31536000
    },
    {
        "permitted": true,
        "super": false,
        "client_id": "JR9JGf6FmTp7bNR4H7NbPb",
        "client_name": "Public client",
        "client_type": "PUBLIC",
        "client_description": "This is a public client.",
        "registration_date": "2022-05-04T13:02:38.558+02:00[Europe/Berlin]",
        "registered_by": "username",
        "refresh_token_expiry": 0
    },
    {
        "source": {"plugin": "source"},
        "permitted": false,
        "super": false,
        "client_id": "6PM7bhd9JrJ6rmJmLf9Jnr",
        "client_name": "Plugin",
        "client_type": "CONFIDENTIAL",
        "client_description": "This is a plugin test client.",
        "registration_date": "2022-05-04T12:59:48.826+02:00[Europe/Berlin]",
        "registered_by": "username",
        "refresh_token_expiry": 7776000
    }
]
</pre>