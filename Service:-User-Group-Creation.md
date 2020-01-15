### ** WARNING: This service is experimental and may change without any notice.

_Creates a user group with the group creator (the authenticated user) as the only member, or updates the user-group if it exists. Other members can be invited to the group by using the [group-member invitation API](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Group-Member-Invitation). In the service URL, group-name is marked with @ as a prefix. If the specified user-group exists, the service returns HTTP status 204 No Content, otherwise 201 Created._ 

_A group creator is the group owner and automatically granted with ```USER_GROUP_ADMIN``` and ```VC_ACCESS_ADMIN``` roles. User group admins have privileges to manage user-group members such as inviting users as group members. On the other hand, VC access admin have privileges to manage group VC such as sharing a VC to the group._

**Available in:** full version

**Method:** PUT

**Service URL:** _root/group/@{group-name}_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Beader, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded |

<br />

**Path Parameter**

| Name     | Required  | Description           | Type      | 
| :------- | :-------- | :-------------------- | :-------- |
| group-name     | yes       | user-group name       | String consisting only of alphabets, underscores, dashes or fullstops |

<br />

**Request body** 

Form parameter

| Name     | Required  | Description           | Type      | 
| :------- | :-------- | :-------------------- | :-------- |
| description | no       | description about the group | String |

## Examples

**Request with cURL**

<pre>
curl --request PUT -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'description=people working on the KorAP project'
      http://localhost:8089/api/v1.0/group/@korap-group
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl --request PUT -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'description=a group of people working on the KorAP project'
      http://localhost:8089/api/v1.0/group/@korap-group
</pre>

**Response**

HTTP/1.1 201 Created (when creating a new user-group)

or

HTTP/1.1 204 No Content (when updating an existing user-group)