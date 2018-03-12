_Edits an existing virtual corpus (VC) based on the given JSON. VC owner/creator can publish a VC and withdraw a VC from publication by setting the virtual corpus type value._

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/edit_

## Parameters

**Header Parameter**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | authentication scheme: Bearer, Api           | Api token from [authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 
| Content-Type  | yes       | content type of the input data | application/json|

**Request body** 

A JSON object (see the request body of the [Virtual Corpus Creation](https://github.com/KorAP/Kustvakt/wiki/Service:-Virtual-Corpus-Creation#parameters) service).

## Examples

**Publishing a virtual corpus**
 
<pre>
curl -H "Content-Type: application/json" 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo' 
      -d '{"id": "1","name": "Goethe group VC","type": "PROJECT",
      "corpusQuery": "corpusSigle=GOE & creationDate since 1820"}' 
      http://localhost:8089/api/vc/edit
</pre>