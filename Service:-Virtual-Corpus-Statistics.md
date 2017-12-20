_Returns statistics of a virtual corpus defined by a collection query._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/statistics_

## Parameters
**Query Parameters:**

| Name   | Required  | Description | Type       | Example     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| collectionQuery     | yes       | a collection query| String     | corpusSigle=GOE |

## Examples

**Request example:**
<pre>
http://localhost:8089/api/statistics?collectionQuery=corpusSigle=GOE
</pre>

**Output example:**
<pre>
{
    "documents": 11,
    "tokens": 665842,
    "sentences": 25074,
    "paragraphs": 772
}
</pre>