_Lists all virtual corpora available to a user._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/user_

## Parameters
**Header Parameter:**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

## Examples

**Request example with cURL:**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/vc/user
</pre>

**Request example with Basic authentication (for testing only):**
<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
      http://localhost:8089/api/vc/user
</pre>