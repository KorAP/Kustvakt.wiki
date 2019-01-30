### ** WARNING: This service is experimental and may change without any notice.

_Creates a user group. The creator of a user group is automatically granted USER_GROUP_ADMIN and VC_ACCESS_ADMIN roles. If mailing is enabled (see [mail setting](https://github.com/KorAP/Kustvakt/wiki/Mail-Setting#enabling-mail)), email invitations to join the group are sent to the users listed as members. Membership status PENDING is assigned to these users._

**Available in:** full version

**Method:** POST

**Service URL:** _root/group/create_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/json|

<br />

**Request body** 

A JSON object with the following attributes:

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| name          | yes       | user group name       | String    |          |
| members       | yes       | a list of usernames to be invited as group members | String[] |

## Examples

**Request with cURL**

<pre>
curl -H 'Content-Type: application/json' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d '{"name": "My group","members": ["marlin", "nemo"]}'
      http://localhost:8089/api/group/create
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/json' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d '{"name": "My group","members": ["marlin", "nemo"]}'
      http://localhost:8089/api/group/create
</pre>