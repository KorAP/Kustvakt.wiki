### ** WARNING: This service is experimental and may change without any notice.

_Adds or deletes roles of active user-group members. Only user-group admins and system admins are allowed._

**Available in:** full version

**Method:** POST

**Service URL:** 
 - _root/group/@{group_name}/role/add_ 
 - _root/group/@{group_name}/role/delete_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|

**Path Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| group_name    | yes       | user-group name     | String    |


**URL-encoded Form Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| member_username | yes       | the username of a group member      | String    |
| role_id       | yes       | role id that should be assign to the member, multiple roles can be assigned by specifying the parameters multiple times       | List<Integer>    |

## Examples

**Request example with cURL**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'member_username=marlin&role_id=1&role_id=2'
     http://localhost:8089/api/v1.0/group/@marlin-group/role/add
</pre>

**Request example with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
     -d 'member_username=nemo&role_id=1&role_id=2' 
     http://localhost:8089/api/v1.0/group/@dory-group/role/add
</pre>

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
     -d 'member_username=nemo&role_id=2'
     http://localhost:8089/api/v1.0/group/@dory-group/role/delete
</pre>


