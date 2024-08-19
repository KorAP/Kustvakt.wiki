### ** WARNING: This service is experimental and may change without any notice.

_Invites users as members of a user-group. Only user-group admins and system admins are allowed. If mailing is enabled (see [mail setting](https://github.com/KorAP/Kustvakt/wiki/Mail-Setting#enabling-mail)), email notifications to join the group are sent to the users listed as members. Membership status PENDING is assigned to the invited users._

**Available in:** full version

**Method:** PUT

**Service URL:** _root/group/@{group_name}/member_

## Parameters

**Header Parameters**

| Name          | Required  | Description | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 
| Content-Type  | yes       | content type of the input data | x-www-form-urlencoded |

<br />

**Path Parameters**

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| group_name    | yes       | user group name       | String    |

<br />

**URL Encoded parameter** 

| Name          | Required  | Description           | Type      | 
| :------------ | :-------- | :-------------------- | :-------- |
| members       | yes       | a list of usernames separated by commas | String |

## Examples

**Request with Basic authentication (for testing only)**

<pre>
curl -H 'Content-Type: application/x-www-form-urlencoded' 
     -H 'Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ='
     -d 'members=pearl,nemo'
      http://localhost:8089/api/v1.0/group/@marlin-group/member
</pre>

**Response**

| Status Code   | Description  | 
| :------------ | :----------- |
| 200           | OK
| 400           | When the group member exists |
| 404           | When the group name is missing or not found |