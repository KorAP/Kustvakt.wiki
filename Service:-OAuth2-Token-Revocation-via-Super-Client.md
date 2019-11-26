_revokes a refresh token of any user-authorized client via a super client, such as Kalamar. When revoking a refresh token, all access tokens associated with the refresh token will also be revoked. User and super client authentications are required in this service._

**Available in:** full version

**Method:** POST

**Service URL:** _root/oauth2/revoke/super_

## Parameters

**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with custom scheme: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 
| Content-Type  | yes       | content type of the input data | application/x-www-form-urlencoded |

**Form Parameters**

| Name        | Required  | Description | Type       |
| :---------  | :-------- | :-----------| :--------- |
| super_client_id   | yes       | a super client id  | String     |
| super_client_secret   | no, for public clients <br> yes, for confidential clients      | the super client secret| String     |
| token       | yes       | a refresh token | String     |


## Examples

**Revoking a refresh token**

<pre>
curl -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=' 
     -H 'Content-Type: application/x-www-form-urlencoded' 
     -d 'super_client_id=fCBbQkAyYzI4NzUxMg&super_client_secret=
         y8KvA9B7eWnlP2fMq1dU&token=kEgl6pY0cSmH5i2DnzJ'
     http://localhost:8089/api/v1.0/oauth2/revoke/super
</pre>
