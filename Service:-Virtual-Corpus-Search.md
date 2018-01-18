_returns a virtual corpus having a specific id._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/search/{vcId}_

## Parameters
**Header Parameter:**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Path Parameter:**

| Name          | Required  | Description           |
| :------------ | :-------- | :-------------------- |
| vcId          | yes       | a virtual corpus id   |

## Examples

**Request example with cURL:**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/vc/search/3
</pre>

**Request example with Basic authentication (for testing only):**
<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
      http://localhost:8089/api/vc/search/3
</pre>

**Output example:**
<pre>
   {
        "id": 3,
        "name": "system VC",
        "type": "predefined",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "ALL",
        "createdBy": "system",
        "numberOfDoc": 11,
        "koralQuery": "{\"collection\":{\"@type\":\"koral:doc\",\"value\":
          \"GOE\",\"match\":\"match:eq\",\"key\":\"corpusSigle\"}}"
    }
</pre>
