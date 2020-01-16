### ** WARNING: This service is experimental and may change without any notice.

_Lists user-groups by username and user-group status. This service is limited only for system management purposes and only allowed for system admins. If username is not specified, lists user-groups of all users. If status is not specified, lists user-groups of all statuses._

**Available in:** full version

**Method:** GET

**Service URL:** _root/group/list/system-admin_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Query Parameters**

| Name       | Required  | Description | Type       | Value     |
| :--------- | :-------- | :-----------| :--------- | :-------- |
| username   | no        | a username  | String     |           |
| status     | no        | user-group status | UserGroupStatus   | ACTIVE, DELETED, HIDDEN |

## Examples

**Request with cURL**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/v1.0/group/list/system-admin?username=pearl&status=HIDDEN'
</pre>

**Request with Basic authentication (for testing only)**

Retrieve user-groups of pearl with status HIDDEN

<pre>
curl -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' 
     'http://localhost:8089/api/v1.0/group/list/system-admin?username=pearl&status=HIDDEN'
</pre>

**Response**

<pre>
[{
    "id": 3,
    "name": "auto group",
    "owner": "system",
    "status": "HIDDEN",
    "members": [{
        "userId": "pearl",
        "status": "ACTIVE",
        "roles": ["VC_ACCESS_MEMBER"]
    }],
    "userMemberStatus": null,
    "userRoles": null
}]
</pre>

User in ```userMemberStatus``` and ```userRoles``` refers to the user requesting the service. In this case, the user is the system admin. Since he/she is not a member of the user-group, the values of ```userMemberStatus``` and ```userRoles``` are null.