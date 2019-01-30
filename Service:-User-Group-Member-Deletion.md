### ** WARNING: This service is experimental and may change without any notice.

_Deletes a user-group member. Only user-group admins of a group are allowed to delete members of that group. Group owner cannot be deleted._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/member/delete/{groupId}/{memberId}_

## Parameters

**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameters**

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| groupId       | yes       | user group id         | Integer    |          |
| memberId      | yes       | username of a group member | String |

## Examples

**Request with cURL**

<pre>
curl -v --request delete
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/group/member/delete/5/pearl'
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -v --request delete
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     'http://localhost:8089/api/group/member/delete/5/pearl'
</pre>
