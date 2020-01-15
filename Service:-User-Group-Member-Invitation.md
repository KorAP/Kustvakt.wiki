### ** WARNING: This service is experimental and may change without any notice.

_Invites users as members of a user-group. Only user-group admins and system admins are allowed. If mailing is enabled (see [mail setting](https://github.com/KorAP/Kustvakt/wiki/Mail-Setting#enabling-mail)), email notifications to join the group are sent to the users listed as members. Membership status PENDING is assigned to the invited users._

**Available in:** full version

**Method:** POST

**Service URL:** _root/group/@{group-name}/invite_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | x-www-form-urlencoded |

<br />

**Path Parameters**
| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| group-name    | yes       | user group name       | String    |


<br />

**URL Encoded parameter** 

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| members       | yes       | a list usernames to be invited as group members separated by commas | String |

## Examples

**Request with cURL**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'members=pearl,tad'
      http://localhost:8089/api/v1.0/group/@marlin-group/invite
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -d 'members=pearl,tad'
      http://localhost:8089/api/v1.0/group/@marlin-group/invite
</pre>
