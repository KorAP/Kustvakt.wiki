### ** WARNING: This service is experimental and may change without any notice.

_Lists all virtual corpora access (VCA) available to a VCA admin._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/access/list_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Query Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| vcId   | yes       | a virtual corpus id| Integer     |

## Examples

**Request with cURL**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/vc/access/list?vcId=2
</pre>

**Request with Basic authentication (for testing only)**

Lists VCAs to dory group VC

<pre>
curl -H 'Authorization: Basic ZG9yeTpwYXNzd29yZA==' 
      http://localhost:8089/api/vc/access/list?vcId=2
</pre>

**Response**
<pre>
[{
    "accessId": 1,
    "createdBy": "dory",
    "vcId": 2,
    "vcName": "group VC",
    "userGroupId": 2,
    "userGroupName": "dory group"
}]
</pre>