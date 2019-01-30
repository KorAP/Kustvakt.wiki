### ** WARNING: This service is experimental and may change without any notice.

_Invites users as members of a user-group. Only user-group admins and system admins are allowed. If mailing is enabled (see [mail setting](https://github.com/KorAP/Kustvakt/wiki/Mail-Setting#enabling-mail)), email invitations to join the group are sent to the users listed as members. Membership status PENDING is assigned to these users._

**Available in:** full version

**Method:** POST

**Service URL:** _root/group/member/invite_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/json|

<br />

**Request body** 

A JSON object with the following attributes:

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| id            | yes       | user group id         | Integer    |          |
| members       | yes       | a list usernames to be invited as group members | String[] |

## Examples

**Request with cURL**

<pre>
curl -H 'Content-Type: application/json' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      -d '{"id": 5,"members": ["pearl, tad"]}'
      http://localhost:8089/api/group/member/invite
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/json' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
      -d '{"id": 5,"members": ["pearl, tad"]}'
      http://localhost:8089/api/group/member/invite
</pre>
