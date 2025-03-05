### ** WARNING: This service is experimental and may change without any notice.

removes access to a virtual corpus for a user-group.

**Available in:** full version

**Method:** DELETE

**Service URL:** _root/vc/~{vc_creator}/{vc_name}/delete/{@group_name}_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

<br />

**Path Parameter**

| Name          | Required  | Description         | Type   | 
| :------------ | :-------- | :------------------ | :----- |
| vc_creator     | yes       | the username of the virtual corpus creator   | String    |
| vc_name        | yes       | virtual corpus name   | String    |
| group_name     | yes       | user-group name       | String    |

## Examples

**Request**
<pre>
curl --request DELETE 
     -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9_tUGxOyFGUlo' 
     http://localhost:8089/api/v1.1/vc/~nemo/wikipedia/@wiki-group
</pre>