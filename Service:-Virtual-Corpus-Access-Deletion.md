### ** WARNING: This service is experimental and may change without any notice.

_deletes a virtual corpus access. This service is only available to users having virtual corpus admin access for the VC._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/vc/access/{access_id}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| access_id   | yes       | the id of the virtual corpus access| Integer     |

## Examples

**Request**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/v1.0/vc/access/12345
</pre>