_Edits an existing virtual corpus based on the given JSON._

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/edit_

## Parameters
**Header Parameter:**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Request body:** JSON with attributes, the same as the request body of [Virtual Corpus Creation](https://github.com/KorAP/Kustvakt/wiki/Service:-Virtual-Corpus-Creation#parameters) service.

## Examples

**Request example with cURL:**

<pre>
curl -H "Content-Type: application/json" 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      -d '{"id": "1","name": "Goethe VC","type": "PRIVATE","createdBy": "username",
      "corpusQuery": "corpusSigle=GOE & creationDate since 1820"}' 
      http://localhost:8089/api/vc/edit
</pre>