### ** WARNING: This service is experimental and may change without any notice.

_Deletes a user setting entry of a user and a given key._

**Available in:** full version

**Method:** DELETE

**Service URL:** _{root}/{api-version}/~{username}/setting/{key}_

## Parameters

**Path parameters**

| name | required | description | type | example | 
| :--- | :------- | :---------- | :--- | :------ | 
| root | yes | the service root URI | String | `http://localhost:8089/api` | 
| api-version | yes | the version of the API | String | v1.0 | 
| username | yes | the username must be the same as the authenticated username | String |  | 
| key | yes | the key of the setting entry to be deleted | String | pos-foundry | 

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with schemes: Api, Bearer | user authentication token:  [Api token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token), [OAuth2 access token](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Token) (Bearer) | 

## Examples

<pre>
curl -v -X DELETE
     -H 'Authorization: Api eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O
       TAxMzQsInN1YiI6InVzZXJuYW1lIiwiaXNzIjoiaHR0cDpcL1wva29yYXAuaWRzLW1
       hbm5oZWltLmRlIn0.p4jHIGeVwTpYAPFiWAd0R8Zcazyg7e9_tUGxOyFGUlo'     
      http://localhost:8089/api/v1.0/~dory/setting/pos-foundry
</pre>




