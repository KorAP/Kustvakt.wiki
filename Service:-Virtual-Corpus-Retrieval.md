### ** WARNING: This service is experimental and may change without any notice.

_returns a virtual corpus with name ```vcName``` and created by the given ```vcCreator```._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/~{vcCreator}/{vcName}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with schemes: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Path Parameter**

| Name          | Required  | Description           |
| :------------ | :-------- | :-------------------- |
| vcCreator     | yes       | username of the vc creator |
| vcName        | yes       | a virtual corpus name   |

## Examples

**Request with cURL**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      http://localhost:8089/api/v1.0/vc/~system/system-vc
</pre>

**Request with Basic authentication (for testing only)**
<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
      http://localhost:8089/api/v1.0/vc/~system/system-vc
</pre>

**Response**
<pre>
   {
        "id": 3,
        "name": "system-vc",
        "type": "system",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "ALL",
        "createdBy": "system",
        "numberOfDoc": 11,
        "numberOfParagraphs": 772,
        "numberOfSentences": 25074,
        "numberOfTokens": 665842,
        "koralQuery": "{\"collection\":{\"@type\":\"koral:doc\",\"value\":
          \"GOE\",\"match\":\"match:eq\",\"key\":\"corpusSigle\"}}"
    }
</pre>
