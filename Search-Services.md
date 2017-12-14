# Search Services

**Available in:** lite and full version

## Search GET
Returns query result for the given query according to the other given parameters.

**Method:** GET

**Service URL:** _root/search_

**Header Parameter (Optional):**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [Authentication Service](https://github.com/KorAP/Kustvakt/wiki/Authentication-Services#get-authentication-token) |

**Query Parameters:**

| Name   | Required  | Description | Type       | Value     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| q      | yes       | search query| String     | depends on ql |
| ql     | yes       | query language| String   | poliqarp, cosmas2, annis, cql, fcsql |
| v      | no        | query language version number| String     | |
| context| no        | result context| String     | “sentence”, “paragraph”, context-pattern: “&lt;nr&gt;-&lt;type&gt;,&lt;nr&gt;-&lt;type&gt;”, where type can be “t” for tokens and “c” for characters - the number defining the number of type in left context (left of the comma) and right context (right of the comma)|
| count  | no       | page length| Integer     | e.g. 25, 50, 100 |
| q      | yes       | search query| String     | depends on ql |
| q      | yes       | search query| String     | depends on ql |
| q      | yes       | search query| String     | depends on ql |
| q      | yes       | search query| String     | depends on ql |





