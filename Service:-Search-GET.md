_Returns query result for the given query according to the other given parameters._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/search_

## Parameters
**Header Parameter (Optional)**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | no       | HTTP authentication with schemes: Bearer, Api | [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) or OAuth2 access token| 

<br />

**Query Parameters**

| Name   | Required  | Description | Type       | Value     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| q      | yes       | search query| String     | depends on ql |
| ql     | yes       | query language| String   | poliqarp, cosmas2, annis, cql, fcsql |
| v      | no        | query language version number| String     |1.1 or 1.2, default: 1.2 (only applicable for CQL) |
| context| no        | result context| String     | "sentence", "paragraph", pattern: "number-type,number-type", where type can be "token" or "char", and number defines the number of occurrences in left context (left of the comma) and right context (right of the comma), e.g. "3-token,3-token"|
| count  | no       | page length| Integer     | e.g. 25, 50, 100 |
| offset | no       | startindex parameter for paging| Integer     | default: 0 |
| page   | no       | startPage parameter for paging (if together with startIndex, startIndex will be used)| Integer     | default: 1 |
| cq     | no       | corpus query defining a collection of texts in which the search should be done| String     | e.g. corpusSigle=GOE & creationDate since 1820|
| cutoff | no       | true to limit search results to one page only, false otherwise| Boolean    | default: false |
| fields | no      | the specified metadata fields names are to be included in the results | String | multiple fields are separated by comma e.g author,textClass |

## Examples

**Request**
<pre>
http://localhost:8089/api/search?q=Wasser&ql=poliqarp
</pre>

**Request with cURL and authentication token**
<pre>
curl -H 'Authorization: Bearer 9zJGaHfIY.aNesHjol36R4a2lsBp7KDnlaroIHSlaTIlntelsk
QWLSjaFNsTZxiodCOgiAVKFxmH1bwmK5D2WCMUs9BV1cRGFK3df85jtlDXeNaNQF3zSL1c9zhSoRE:NvC
odkTVb3YEKDyJQbdz4nw8CRxod' 'http://localhost:8089/api/search?q=Wasser&ql=poliqarp'
</pre>

**Response**
<pre>
{
    "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
    "meta": {
        "count": 25,
        "startIndex": 0,
        "timeout": 120000,
        "context": {
            "left": [
                "token",
                6
            ],
            "right": [
                "token",
                6
            ]
        },
        "fields": [
            "pubDate",
            "subTitle",
            "author",
            "pubPlace",
            "title",
            "textSigle",
            "UID",
            "ID",
            "layerInfos",
            "corpusSigle",
            "docSigle",
            "corpusID",
            "textClass",
            "availability"
        ],
        "version": "0.55.9",
        "benchmark": "0.420108313 s",
        "totalResults": 188,
        "serialQuery": "tokens:s:Wasser",
        "itemsPerPage": 25
    },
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
        "@type": "koral:token",
        "idn": "Wasser_0",
        "rewrites": [{
            "@type": "koral:rewrite",
            "src": "Kustvakt",
            "operation": "operation:injection",
            "scope": "idn"
        }]
    },
    "matches": [
        {
            "field": "tokens",
            "pubPlace": "München",
            "textSigle": "GOE/AGI/00000",
            "docSigle": "GOE/AGI",
            "corpusSigle": "GOE",
            "title": "Italienische Reise",
            "subTitle": "Auch ich in Arkadien!",
            "author": "Goethe, Johann Wolfgang von",
            "availability": "ACA-NC",
            "layerInfos": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans 
                dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens 
                opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens",
            "startMore": true,
            "endMore": true,
            "license": "ACA-NC",
            "snippet": "&lt;span class=\"context-left\"&gt;&lt;span class=\"more\"&gt;
                &lt;\/span&gt;Tirschenreuth steigt das Land noch. die &lt;\/span&gt;
                &lt;span class=\"match\"&gt;&lt;mark&gt;Wasser&lt;\/mark&gt;&lt;\/span&gt;&lt;span 
                class=\"context-right\"&gt; fließen einem entgegen, nach der 
                Eger&lt;span class=\"more\"&gt;&lt;\/span&gt;&lt;\/span&gt;",
            "matchID": "match-GOE/AGI/00000-p234-235",
            "pubDate": "1982",
            "UID": 0
        }    
    ]
}
</pre>