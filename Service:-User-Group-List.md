### ** WARNING: This service is experimental and may change without any notice.

_Lists all user-groups in which a user is an active or a pending member. Information about members of a user-group is restricted only to active members with USER_GROUP_ADMIN role._

**Available in:** full version

**Method:** GET

**Service URL:** _root/group_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

## Examples

**Request with cURL:**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/v1.0/group
</pre>

**Request with Basic authentication (for testing only):**

Retrieve user-groups of marlin

<pre>
curl -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk' 
      http://localhost:8089/api/v1.0/group
</pre>

**Response**

Since marlin has member status ```PENDING``` and does not have any role in ```dory group```, members of ```dory group``` are not shown. User in ```userMemberStatus``` and ```userRoles``` refers to the user requesting the service. In this example, they describe marlin's member status and roles in the corresponding user-groups.

<pre>
[
    {
        "id": 1,
        "name": "marlin group",
        "owner": "marlin",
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
        "userMemberStatus": "ACTIVE",
        "userRoles": [
            "USER_GROUP_ADMIN",
            "VC_ACCESS_ADMIN"
        ]
    },
    {
        "id": 2,
        "name": "dory group",
        "owner": "dory",
        "userMemberStatus": "PENDING",
        "userRoles":[]
    }
]
</pre>