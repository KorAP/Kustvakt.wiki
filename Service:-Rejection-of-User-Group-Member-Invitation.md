### ** WARNING: This service is deprecated starting from Kustvakt version 0.75 and will be completely removed in API v1.1.

_Sends a rejection to join a user group._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/group/@{group_name}/unsubscribe_

## Parameters
**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

**Path Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| group_name    | yes       | user-group name     | String |

## Examples

**Request example with cURL**

<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/v1.0/group/@marlin-group/unsubscribe
</pre>

**Request example with Basic authentication (for testing only)**

<pre>
curl -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk'      
     http://localhost:8089/api/v1.0/group/@marlin-group/unsubscribe
</pre>
