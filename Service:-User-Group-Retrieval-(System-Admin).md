### ** WARNING: This service is experimental and may change without any notice.

_Retrieves a user group by group-name. This function is limited for system admins._

**Available in:** full version

**Method:** GET

**Service URL:** _root/group/{group-name}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name       | Required  | Description | Type       |
| :--------- | :-------- | :-----------| :--------- |
| group-name | yes        | a group name  | String     |

## Examples

**Request with cURL**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/v1.0/group/@marlin-group'
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' 
     'http://localhost:8089/api/v1.0/group/@marlin-group'
</pre>

**Response**

<pre>
{
    "id": 1,
    "name": "marlin group",
    "owner": "marlin",
    "status": "ACTIVE",
    "members": [
        {
            "userId": "marlin",
            "status": "ACTIVE",
            "roles": [
                "USER_GROUP_ADMIN",
                "VC_ACCESS_ADMIN"
            ]
        },
        {
            "userId": "dory",
            "status": "ACTIVE",
            "roles": [
                "USER_GROUP_ADMIN",
                "VC_ACCESS_ADMIN"
            ]
        }
    ],
    "userMemberStatus": null,
    "userRoles": null
}
</pre>