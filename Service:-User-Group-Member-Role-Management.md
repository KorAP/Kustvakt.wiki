### ** WARNING: This service is experimental and may change without any notice.

_Adds or deletes roles of active user-group members. Only user-group admins and system admins are allowed._

**Available in:** full version

**Method:** POST

**Service URL:** 
 - _root/group/member/role/add_ 
 - _root/group/member/role/delete_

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
| memberUsername       | yes       | the username of a group member      | String    |
| roleIds       | yes       | a list of role ids       | List<Integer>    |

## Examples

**Request example with cURL**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'groupId=5&memberUsername=marlin&roleIds=1&roleIds=2'
     http://localhost:8089/api/group/member/role/add
</pre>

**Request example with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
     -d 'groupId=2&memberUsername=nemo&roleIds=1&roleIds=2' 
     http://localhost:8089/api/group/member/role/add 
</pre>

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
     -d 'groupId=2&memberUsername=nemo&roleIds=2'
     http://localhost:8089/api/group/member/role/delete
</pre>


