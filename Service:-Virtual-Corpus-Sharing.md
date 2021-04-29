### ** WARNING: This service is experimental and may change without any notice.

_allows users to share their virtual corpora (VC) with a group of users. This service is only available for group members with VC-access admin rights._

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/~{vc_creator}/{vc_name}/share/@{group_name}_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| vc_creator     | yes       | the username of the virtual corpus creator   | String    |
| vc_name        | yes       | virtual corpus name   | String    |
| group_name     | yes       | user-group name       | String    |

## Examples

Sharing marlin-vc to marlin-group

**Request with cURL**

<pre>
curl --request POST 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/v1.0/vc/~marlin/marlin-vc/share/@marlin-group
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl --request POST 
     -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk' 
     http://localhost:8089/api/v1.0/vc/~marlin/marlin-vc/share/@marlin-group
</pre>