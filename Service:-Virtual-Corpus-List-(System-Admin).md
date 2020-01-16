### ** WARNING: This service is experimental and may change without any notice.

_Lists virtual corpora by creator and type. This service is limited for system admins. If type is not specified, retrieves virtual corpora of all types. If createdBy is not specified, retrieves virtual corpora of all users._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc/list/system-admin_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer, Api           | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Query Parameters**

| Name       | Required  | Description | Type       | Value     |
| :--------- | :-------- | :-----------| :--------- | :-------- |
| createdBy  | no        | virtual corpus creator  | String     | a username          |
| type       | no        | virtual corpus type | VirtualCorpusType   | SYSTEM, PROJECT, PRIVATE, PUBLISHED |

## Examples

**Request with cURL**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
     'http://localhost:8089/api/v1.0/vc/list/system-admin?createdBy=dory&type=PROJECT'
</pre>

**Request with Basic authentication (for testing only)**

Retrieve user-groups of pearl with status HIDDEN

<pre>
curl -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' 
     'http://localhost:8089/api/v1.0/vc/list/system-admin?createdBy=dory&type=PROJECT'
</pre>

**Output example:**

<pre>
[{
    "id": 2,
    "name": "group-vc",
    "type": "project",
    "status": "experimental",
    "description": "test vc",
    "requiredAccess": "PUB",
    "createdBy": "dory",
    "numberOfDoc": 4,
    "numberOfParagraphs": 283,
    "numberOfSentences": 14027,
    "numberOfTokens": 386440,
    "koralQuery": "{\"collection\": { \"@type\": \"koral:docGroup\", \"operands\": 
    [ { \"@type\": \"koral:doc\", \"key\": \"corpusSigle\", \"match\": \"match:eq\", 
    \"value\": \"GOE\" }, { \"@type\": \"koral:doc\", \"key\": \"creationDate\", 
    \"match\": \"match:leq\", \"type\": \"type:date\", \"value\": \"1810\" } ], 
    \"operation\": \"operation:and\" }}"
}]
</pre>

