### ** WARNING: This service is experimental and may change without any notice.

_This web-service returns the username of the authenticated user. An OAuth2 client may need to this information, e.g. to use virtual corpus web-services. Usernames are used in KorAP as part of URLs defining virtual corpus location in the web (see [Virtual corpus creation](https://github.com/KorAP/Kustvakt/wiki/Service:-Virtual-Corpus-Creation))._

_This web-service requires OAuth2 authorization scope `user_info`. OAuth2 clients can ask users for the scope when sending [OAuth2 authorization requests](https://github.com/KorAP/Kustvakt/wiki/Service:-OAuth2-Authorization-Code)._

**Available in:** full version

**Method:** GET

**Service URL:** _root/user/info_

**OAuth2 scope:** user_info 

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

## Examples

```
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O'
      http://localhost:8089/api/v1.0/user/info
```
**Response**

```
{
  "username" : "dory"
}
```
