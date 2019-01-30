### ** WARNING: This service is experimental and may change without any notice.

_Sends a rejection to join a user group._

**Available in:** full version

**Method:** POST

**Service URL:** _root/group/unsubscribe_

## Parameters
**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|


**URL-encoded Form Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| groupId       | yes       | user-group id       | int    |

## Examples

**Request example with cURL**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'groupId=5'
     http://localhost:8089/api/group/unsubscribe
</pre>

**Request example with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk' 
     -d 'groupId=5'
     http://localhost:8089/api/group/unsubscribe
</pre>
