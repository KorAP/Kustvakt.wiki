_Returns query result for the given query according to the other given parameters._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/search_

## Parameters
**Header Parameter (Optional)**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | no       | HTTP authentication with schemes: Bearer, Api | OAuth2 access token or [user authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-User-Authentication-Token) | 

<br />

**Query Parameters**

| Name   | Required  | Description | Type       | Value     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| q      | yes       | search query| String     | depends on ql |
| ql     | yes       | query language| String   | poliqarp, cosmas2, annis, cql, fcsql |
| v      | no        | query language version number| String     |1.1 or 1.2, default: 1.2 (only applicable for CQL) |
| context| no        | result context| String     | sentence <br/> paragraph <br/> [number]-[type],[number]-[type] <br/>    where type can be _token_ or _char_, and number defines the number of occurrences in left context (left of the comma) and right context (right of the comma), e.g. 3-token,3-token|
| count  | no       | page length| Integer     | e.g. 25, 50, 100 |
| offset | no       | startindex parameter for paging| Integer     | default: 0 |
| page   | no       | startPage parameter for paging (if together with startIndex, startIndex will be used)| Integer     | default: 1 |
| cq     | no       | corpus query defining a collection of texts in which the search should be done| String     | e.g. corpusSigle=GOE & creationDate since 1820|
| cutoff | no       | true to limit search results to one page only, false otherwise| Boolean    | default: false |
| fields | no      | only the specified metadata fields names are to be included in the results | String | multiple fields are separated by comma e.g author,textClass |
| access-rewrite-disabled | no | determine if access rewrite should be disabled. If set true, searching within copyrighted data for unauthenticated users is allowed, but only the public metadata of the results (without text snippets) are included in the response. | boolean     | default = false |
| show-tokens | no       | determine if the match snippets should be shown as tokens in the results | boolean     | default=false |

## Examples

### ** WARNING: **

* The _rewrites_ format is experimental and may change without any notice.</li>
* The overall _response_ format is temporary and will be changed once it has been specified in the [KoralQuery documentation](http://korap.github.io/Koral/#response-type).</li>



**Request**
<pre>
http://localhost:8089/api/v1.0/search?q=Wasser&ql=poliqarp
</pre>

**Request with cURL and authentication token**

<pre>
curl -H 'Authorization: Bearer 9zJGaHfIY.aNesHjol36R4a2lsBp7KDnlaro' 
        'http://localhost:8089/api/v1.0/search?q=Wasser&ql=poliqarp'
</pre>

**Response**

<pre>
{
    "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
    "meta": {
        "count": 25,
        "startIndex": 0,
        "timeout": 10000,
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
            "textSigle",
            "author",
            "docSigle",
            "availability",
            "title",
            "pubDate",
            "UID",
            "corpusID",
            "textClass",
            "subTitle",
            "layerInfos",
            "ID",
            "pubPlace",
            "corpusSigle"
        ],
        "version": "0.58.3",
        "benchmark": "76.44206299999999 ms",
        "totalResults": 29,
        "serialQuery": "tokens:s:Wasser",
        "itemsPerPage": 25
    },
    "query": {
        "@type": "koral:token",
        "wrap": {
            "@type": "koral:term",
            "match": "match:eq",
            "layer": "orth",
            "key": "Wasser",
            "foundry": "opennlp",
            "rewrites": [{
                "@type": "koral:rewrite",
                "src": "Kustvakt",
                "operation": "operation:injection",
                "scope": "foundry"
            }]
        }
    },
    "collection": {
        "@type": "koral:doc",
        "match": "match:eq",
        "type": "type:regex",
        "value": "CC-BY.*",
        "key": "availability",
        "rewrites": [{
            "@type": "koral:rewrite",
            "src": "Kustvakt",
            "operation": "operation:insertion",
            "scope": "availability(FREE)"
        }]
    },
    "matches": [
        {
            "field": "tokens",
            "pubPlace": "München",
            "textSigle": "GOE/AGA/01784",
            "docSigle": "GOE/AGA",
            "corpusSigle": "GOE",
            "title": "Belagerung von Mainz",
            "author": "Goethe, Johann Wolfgang von",
            "availability": "CC-BY-SA",
            "layerInfos": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans 
              dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens 
              opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens",
            "startMore": true,
            "endMore": true,
            "license": "CC-BY-SA",
            "snippet": "&lt;span class=\"context-left\">&lt;span class=\"more\">
              &lt;\/span>feuerte unausgesetzt in Prellschüssen auf dem &lt;\/span>
              &lt;span class=\"match\">&lt;mark>Wasser&lt;\/mark>&lt;\/span>&lt;span class=
              \"context-right\">; für mich ein ganz neues Schauspiel&lt;span 
              class=\"more\">&lt;\/span>&lt;\/span>",
            "matchID": "match-GOE/AGA/01784-p3819-3820",
            "pubDate": "1982",
            "UID": 0
        },
        ... 
    ]
}
</pre>

**Request public metadata only**

<pre>
http://localhost:8089/api/v1.0/search?q=Monnemer&ql=poliqarp&fields=textSigle,
title,availablility&access-rewrite-disabled=true
</pre>

**Response**

<pre>
{
    "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
    "meta": {
        "count": 25,
        "startIndex": 0,
        "timeout": 90000,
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
            "textSigle",
            "title",
            "availability"
        ],
        "version": "0.58.6",
        "benchmark": "2.468317367 s",
        "totalResults": 540,
        "serialQuery": "tokens:s:Monnemer",
        "itemsPerPage": 25
    },
    "query": {
        "@type": "koral:token",
        "wrap": {
            "@type": "koral:term",
            "match": "match:eq",
            "layer": "orth",
            "key": "Monnemer",
            "foundry": "opennlp",
            "rewrites": [{
                "@type": "koral:rewrite",
                "src": "Kustvakt",
                "operation": "operation:injection",
                "scope": "foundry"
            }]
        }
    },
    "collection": {
        "operands": [
            {
                "@type": "koral:doc",
                "match": "match:eq",
                "type": "type:regex",
                "value": "CC-BY.*",
                "key": "availability"
            },
            {
                "operands": [
                    {
                        "@type": "koral:doc",
                        "match": "match:eq",
                        "type": "type:regex",
                        "value": "ACA.*",
                        "key": "availability"
                    },
                    {
                        "operands": [
                            {
                                "@type": "koral:doc",
                                "match": "match:eq",
                                "type": "type:regex",
                                "value": "QAO-NC",
                                "key": "availability"
                            },
                            {
                                "@type": "koral:doc",
                                "match": "match:eq",
                                "type": "type:regex",
                                "value": "QAO.*",
                                "key": "availability"
                            }
                        ],
                        "@type": "koral:docGroup",
                        "operation": "operation:or"
                    }
                ],
                "@type": "koral:docGroup",
                "operation": "operation:or"
            }
        ],
        "@type": "koral:docGroup",
        "operation": "operation:or",
        "rewrites": [{
            "@type": "koral:rewrite",
            "src": "Kustvakt",
            "operation": "operation:insertion",
            "scope": "availability(ALL)"
        }]
    },
    "matches": [
         {
            "matchID": "match-WUD17/H48/23706-p68254-68255",
            "UID": 0,
            "textSigle": "WUD17/H48/23706",
            "availability": "CC-BY-SA",
            "title": "Benutzer Diskussion:Hans50/Archiv"
        },
        {
            "matchID": "match-DPA16/JUN/16996-p50-51",
            "UID": 0,
            "textSigle": "DPA16/JUN/16996",
            "availability": "QAO-NC-LOC:ids",
            "title": "6357"
        },
        ...
    ]
}
</pre>
 