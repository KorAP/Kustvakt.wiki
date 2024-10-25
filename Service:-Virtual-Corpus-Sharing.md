### ** WARNING: This service is experimental and may change without any notice.

allows users to share their virtual corpora (VC) with a group of users. This service is only available for group admins and requires authorization scope `share_vc`.

**Available in:** full version

**Method:** POST

**Service URL:** _root/vc/~{vc_creator}/{vc_name}/share/@{group_name}_

## Parameters
**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

<br />

**Path Parameters** 

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| vc_creator     | yes       | the username of the virtual corpus creator   | String    |
| vc_name        | yes       | virtual corpus name   | String    |
| group_name     | yes       | user-group name       | String    |

## Examples

Sharing marlin-vc to marlin-group

**Request with cURL**

<pre>
curl --request POST 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE' 
     http://localhost:8089/api/v1.0/vc/~marlin/marlin-vc/share/@marlin-group
</pre>

**Request with Basic authentication (for testing only)**

<pre>
curl --request POST 
     -H 'Authorization: Basic bWFybGluOnBhc3N3b3Jk' 
     http://localhost:8089/api/v1.0/vc/~marlin/marlin-vc/share/@marlin-group
</pre>

** Response **

| HTTP Status Code    | Description  | 
| :-----------------  | :----------- |
| 200 OK              | successful request |
| 400 Bad Request     | when fieldName is null |
| 415 Unsupported Media Type | when the request method (e.g. GET) is incorrect. |
| 401 Unauthorized    | when the operation is not permitted, e.g. user doesn't log in. |