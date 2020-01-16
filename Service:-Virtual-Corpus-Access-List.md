### ** WARNING: This service is experimental and may change without any notice.

_Lists all virtual corpora accesses available to the authenticated user, if the user have virtual corpus access admin rights. If the ```groupName``` is specified, lists only the virtual corpora accesses available to the group. In this case, the authenticated user must have the virtual corpus admin right for the group._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/access/_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Query Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| groupName   | no       | a user group name| String     |

## Examples

**Request with cURL**

List all virtual corpus accesses available to the authenticated user
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/v1.0/vc/access
</pre>

**Response**

<pre>
[
    {
        "accessId": 2,
        "createdBy": "marlin",
        "vcId": 4,
        "vcName": "published-vc",
        "userGroupId": 1,
        "userGroupName": "marlin-group"
    },
    {
        "accessId": 4,
        "createdBy": "marlin",
        "vcId": 5,
        "vcName": "marlin-vc",
        "userGroupId": 1,
        "userGroupName": "marlin-group"
    },
    {
        "accessId": 1,
        "createdBy": "dory",
        "vcId": 2,
        "vcName": "group-vc",
        "userGroupId": 2,
        "userGroupName": "dory-group"
    }
]
</pre>

**Request with Basic authentication (for testing only)**

Lists virtual corpus accesses available to dory-group

<pre>
curl -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
      http://localhost:8089/api/v1.0/vc/access?groupName=dory-group
</pre>

**Response**
<pre>
[{
    "accessId": 1,
    "createdBy": "dory",
    "vcId": 2,
    "vcName": "group-vc",
    "userGroupId": 2,
    "userGroupName": "dory group"
}]
</pre>