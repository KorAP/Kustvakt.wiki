### ** WARNING: This service is experimental and may change without any notice.

Deletes a virtual corpus of a user.

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/vc/~{vc_creator}/{vc_name}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

<br />

**Path Parameter**

| Name   | Required  | Description | Type       | 
| :----- | :-------- | :-----------| :--------- |
| vc_creator   | yes     | the username of the virtual corpus creator, must be the same as the authenticated user| String     |
| vc_name   | yes     | the name of the virtual corpus| String     |

## Examples

**Request**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE' 
     http://localhost:8089/api/v1.0/vc/~dory/dory-vc
</pre>