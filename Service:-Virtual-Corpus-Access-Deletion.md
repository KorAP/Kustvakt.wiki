### ** WARNING: This web-service is DEPRECATED from Kustvakt version 0.75 and will be completely removed from API v1.1.
### ** WARNING: This service is experimental and may change without any notice.

deletes a virtual corpus access. This service is only available to users having virtual corpus admin access for the VC.

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/vc/access/{access_id}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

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