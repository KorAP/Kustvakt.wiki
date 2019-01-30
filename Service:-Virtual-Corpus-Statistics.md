### ** WARNING: This service is experimental and may change without any notice.

_Returns statistics of a virtual corpus defined by a corpus query. If no corpus query is given, returns statistics of the whole corpus index._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/statistics_

## Parameters
**Query Parameter**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| corpusQuery     | no       | a corpus query defining a virtual corpus. If not given, statistics of the whole corpus index will be returned. | String     | corpusSigle=GOE |

## Examples

**Request**
<pre>
http://localhost:8089/api/statistics?corpusQuery=corpusSigle=GOE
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