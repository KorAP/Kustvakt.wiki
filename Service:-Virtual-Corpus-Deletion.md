### ** WARNING: This service is experimental and may change without any notice.

_Deletes a virtual corpus of a user._

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/vc/delete/{vcId}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| vcId   | yes       | the id of the virtual corpus| Integer     |

## Examples

**Request**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     http://localhost:8089/api/vc/delete/12345
</pre>