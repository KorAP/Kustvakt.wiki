### ** WARNING: This service is disabled and not maintained anymore.

_Returns a JSON-LD query serialization of the given search query. The JSON-LD serialization is a KoralQuery representation of the search query. This service neither run the search query nor return any query results._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/query_

## Parameters
**Query Parameters**

see [query parameters of the search service with GET method](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-GET#parameters) 

## Examples

**Request**
<pre>
http://localhost:8089/api/query?q=[orth=Wasser]&ql=poliqarp
</pre>

**Response**

*WARNING: Rewrites format is experimental and may change without any notice.*

<pre>
{
    "@context": "http://korap.ids-mannheim.de/ns/koral/0.3/context.jsonld",
    "query": {
        "wrap": {
            "@type": "koral:term",
            "layer": "orth",
            "match": "match:eq",
            "key": "Wasser",
            "foundry": "opennlp",
            "rewrites": [{
                "@type": "koral:rewrite",
                "src": "Kustvakt",
                "operation": "operation:injection",
                "scope": "foundry"
            }]
        },
        "@type": "koral:token"
    },
    "meta": {
        "count": 13,
        "context": "sentence"
    }
}
</pre>
