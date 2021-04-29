### ** WARNING: This service is experimental and may change without any notice.

_Deletes a user-group member. Only the user-group admins of a group are allowed to delete members of that group. Group owner cannot be deleted._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/@{group_name}/~{member_username}_

## Parameters

**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameters**

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| group_name       | yes       | user-group name         | String    |
| member_username   | yes       | username of a group member | String |

## Examples

**Request with cURL**

<pre>
curl -v --request delete
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/v1.0/group/@marlin-group/~pearl'
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -v --request delete
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     'http://localhost:8089/api/v1.0/group/@marlin-group/~pearl'
</pre>
