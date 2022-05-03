### ** WARNING: This service is experimental and may change without any notice.

_retrieves information of a registered OAuth2 client. If the OAuth2 client is a plugin, the information includes the plugin source._ 

_This service is not part of the general OAuth2 specification. It requires user authentication._ 


**Available in:** full version

**Method:** GET

**Service URL:** _root/oauth2/client/{client_id}_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path parameters**

| Name        | Required  | Description | Type       | 
| :---------- | :-------- | :-----------| :--------- | 
| client_id | yes | A client identifier obtained on [client registration](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Client-Registration) | String     |


## Examples

**Request**

<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     http://localhost:8089/api/v1.0/oauth2/client/r6RMbLdMG3n4JLbMt9Ndbm
</pre>

**Response**
<pre>
{
    "id": "r6RMbLdMG3n4JLbMt9Ndbm",
    "name": "My desktop client",
    "description": "a  desktop client",
    "url": "http://desktop.client.com",
    "redirect_uri": "http://desktop.client.com/redirect",
    "type": "CONFIDENTIAL",
    "source": {"name":"plugin"},
    "permitted": true,
    "registered_by": "username",
    "registration_date": "2022-04-26T08:29:29.554+02:00[Europe/Berlin]",
    "refresh_token_expiry": 31536000
}
</pre>