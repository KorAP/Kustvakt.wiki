### ** WARNING: This service is experimental and may change without any notice.

_Returns statistics of a virtual corpus defined by a corpus query. If no corpus query is given, returns statistics of the whole corpus index._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/{version}/statistics_

## Parameters
**Path Parameter**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| version | no       | API version to use. If no version is specified, any request is redirected to the API with latest version. | String     | v1.0 |

**Query Parameter**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| cq     | no       | a URL-encoded corpus query defining a virtual corpus. If not given, statistics of the whole corpus index will be returned. | String     | corpusSigle%3DGOE |

## Examples

**Request**
<pre>
http://localhost:8089/api/v1.0/statistics?cq=corpusSigle%3DGOE
</pre>

**Response**
<pre>
{
    "documents": 11,
    "tokens": 665842,
    "sentences": 25074,
    "paragraphs": 772
}
</pre>