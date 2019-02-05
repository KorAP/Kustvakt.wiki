### ** WARNING: This service is experimental and may change without any notice.

_Retrieves settings of a user. User settings contains user preferences for various default settings, for instance default foundries for specific layers such as lemma and part of speech._

**Available in:** full version

**Method:** GET

**Service URL:** _{root}/{api-version}/~{username}/setting_

## Parameters

**Path parameters**

| name | required | description | type | example | 
| :--- | :------- | :---------- | :--- | :------ | 
| root | yes | the service root URI | String | `http://localhost:8089/api` | 
| api-version | yes | the version of the API | String | v1.0 | 
| username | yes | the username must be the same as the authenticated username | String |  | 


**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with schemes: Api, Bearer          | user authentication token:  [Api token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token), [OAuth2 access token](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Token) (Bearer) | 

## Examples

In the following example, multiple values are separated by empty space, see "metadata".

<pre>
curl -H 'Authorization: Api eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo'     
      http://localhost:8089/api/v1.0/~dory/setting
</pre>

**Response**

This is only an example. Setting keys are not strictly defined.

<pre>
{
    "pos-foundry": "marmot",
    "resultPerPage": "25",
    "metadata": "author title textSigle availability"
}
</pre>