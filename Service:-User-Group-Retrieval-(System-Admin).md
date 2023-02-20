### ** WARNING: This service is experimental and may change without any notice.

_Retrieves a user group by group-name. This function is limited for system admins._

**Available in:** full version

**Method:** GET

**Service URL:** _root/admin/group/{group-name}_

## Parameters
**Header Parameter**

| Name          | Required  | HTTP Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer  | OAuth2 access token | 

<br />

**Path Parameter**

| Name       | Required  | Description | Type       |
| :--------- | :-------- | :-----------| :--------- |
| group-name | yes        | a group name  | String     |

## Examples

**Request with cURL**
```
curl -H 'Authorization: Bearer f70p9lBCIufy_9LYEef2jQzJLlBMpc1egkv4dCBxcD3A'
     'http://localhost:8089/api/v1.0/admin/group/@marlin-group'
```

**Request with Basic authentication (for testing only)**

Username (admin) and password (password) are encoded in Base64 as the basic token.

```
curl -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' 
     'http://localhost:8089/api/v1.0/admin/group/@marlin-group'
```

**Response**

```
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
```