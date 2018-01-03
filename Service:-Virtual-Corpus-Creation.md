_Creates a virtual corpus based on the given JSON._

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/create_

## Parameters
**Header Parameter:**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Request body:** JSON with the following attributes:

| Name          | Required  | Description           | Type      | Value /Example |
| :------------ | :-------- | :-------------------- | :-------- |:---------- |
| name          | yes       | virtual corpus name   | String    | Goethe VC           |
| type          | yes       | virtual corpus type   | VirtualCorpusType (enum) | PREDEFINED <br /> PROJECT <br /> PRIVATE <br /> PUBLISHED |
| collectionQuery | yes     | collection query defining the VC | String  | corpusSigle=GOE & creationDate since 1820 |
| definition      | no      | a link to a VC definition file   | String    |  |
| description     | no      | description of the virtual corpus   | String    | collection of Goethe works published since 1982 |
| status          | no      | the status of the virtual corpus   | String    | e.g. experimental, stable |
| createdBy       | yes     | the username of the virtual corpus creator | String    | username           |

## Examples

**Request example with cURL:**

<pre>
curl -H "Content-Type: application/json" 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      -d '{"name": "Goethe VC","type": "PRIVATE","createdBy": "username",
      "collectionQuery": "corpusSigle=GOE & creationDate since 1820"}' 
      http://localhost:8089/api/vc/create
</pre>

**Request example with Basic authentication (for testing only):**

<pre>
curl -H "Content-Type: application/json" 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
      -d '{"name": "Goethe VC","type": "PRIVATE","createdBy": "username",
      "collectionQuery": "corpusSigle=GOE & creationDate since 1820"}' 
      http://localhost:8089/api/vc/create
</pre>
