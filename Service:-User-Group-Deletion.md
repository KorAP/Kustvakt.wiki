### ** WARNING: This service is experimental and may change without any notice.

_Deletes a user group of a user. Only group owners and system admins can delete user-groups._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/@{group-name}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| group-name   | yes    | the user-group name | String     |

## Examples

**Request**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/v1.0/group/@korap-group
</pre>

