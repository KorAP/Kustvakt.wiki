### ** WARNING: This service is experimental and may change without any notice.

_allows users to share their virtual corpora (VC) with a group of users. This service is only available for group members with VC-access (VCA) admin rights._

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/access/share_

## Parameters
**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Api           | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded|

<br />

**Request body** 

URL-encoded Form Parameters

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| vcId          | yes       | virtual corpus id   | int    |
| groupId       | yes       | user-group id       | int    |

## Examples

**Request with cURL**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     -d 'vcId=5&groupId=1'
     http://localhost:8089/api/vc/access/share
</pre>

**Request with Basic authentication (for testing only)**

Sharing marlin VC to marlin group

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk' 
     -d 'vcId=5&groupId=1'
     http://localhost:8089/api/vc/access/share
</pre>