### ** WARNING: This service is experimental and may change without any notice.

_Returns statistics of a virtual corpus described in KoralQuery. If no KoralQuery is given, returns statistics of the whole corpus index._

**Available in:** lite and full version

**Method:** POST

**Service URL:** _root/{version}/statistics_

## Parameters

**Header Parameters**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Content-Type  | yes       | content type of the input data | application/json |


**Request body**

KoralQuery defining a virtual corpus.

## Examples

**Request**
<pre>
curl -H 'Content-Type: application/json'
     -d '{"collection": {"@type": "koral:doc","key": "availability",
        "match": "match:eq","type": "type:regex","value": "CC-BY.*"}}'
     http://localhost:8089/api/v1.0/statistics
</pre>

**Response**
<pre>
{
    "documents": 2,
    "tokens": 72770,
    "sentences": 2985,
    "paragraphs": 128
}
</pre>