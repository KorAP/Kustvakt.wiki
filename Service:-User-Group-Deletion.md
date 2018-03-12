_Deletes a user group of a user. Only group owners and system admins can delete user-groups._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/delete_

## Parameters
**Header Parameter:**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Query Parameters:**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| groupId   | yes    | the id of the user-group| Integer     |

## Examples

**Request example:**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/group/delete?groupId=5
</pre>

