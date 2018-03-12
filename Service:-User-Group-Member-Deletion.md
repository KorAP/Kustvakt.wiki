_Deletes a user-group member. Only user-group admins of a group are allowed to delete members of that group. Group owner cannot be deleted._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/member/delete_

## Parameters

**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Query Parameters**

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| groupId       | yes       | user group id         | Integer    |          |
| memberId      | yes       | username of a group member | String |

## Examples

**Request example with cURL:**

<pre>
curl -v --request delete
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/group/member/delete?groupId=5&memberId=pearl'
</pre>

**Request example with Basic authentication (for testing only):**

<pre>
curl -v --request delete
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     'http://localhost:8089/api/group/member/delete?groupId=5&memberId=pearl'
</pre>
