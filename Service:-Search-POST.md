### ** WARNING: This service is unstable and in testing.**

_Returns query result for the given JSON query._

**Available in:** lite and full version

**Method:** POST

**Service URL:** _root/search_

## Parameters

**Header Parameter (Optional)** 

see [Search GET](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-GET#parameters) header parameter

**Request body** 

KoralQuery (see [documentation](http://korap.github.io/Koral/) and [Query Serialization example](https://github.com/KorAP/Kustvakt/wiki/Service:-Query-Serialization))

## Examples

**Request example with cURL**

<pre> curl -d '{"query":{"wrap":{"@type":"koral:term","layer":"orth", "match":"match:eq","key":"Wasser"},"@type":"koral:token"}}' http://localhost:8089/api/search </pre>

**Request example using an external file**
<pre> curl -d @koralQueryFile 'http://localhost:8089/api/search'
</pre>

**Output example**

See [Search GET example](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-GET#examples)


