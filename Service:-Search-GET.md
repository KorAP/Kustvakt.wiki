_Returns query result for the given query according to the other given parameters._

_This service can be used to retrieve public metadata of the query results only. See [Search Public Metadata](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-Public-Metadata) for an example._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/search_

## Parameters
**Header Parameter (Optional)**

| Name          | Required  | Description | Example     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | no       | HTTP authentication scheme Bearer and OAuth2 access token | Bearer  9zJGaHfIY.aNesHjol36R4a2lsBp7KDnlaro| 

<br />

**Query Parameters**

| Name   | Required  | Description | Type       | Value     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| q      | yes       | search query| String     | depends on ql |
| ql     | yes       | query language| String   | `poliqarp`, `cosmas2`, `annis`, `cql`, `fcsql` |
| v      | no        | query language version number| String     |`1.1` or `1.2`, default: 1.2 (only applicable for CQL) |
| context| no        | result context| String     | `sentence` <br/> `paragraph` <br/> `[number]-[type],[number]-[type]` <br/>    where type can be _token_ or _char_, and number defines the number of occurrences in left context (left of the comma) and right context (right of the comma), e.g. 3-token,3-token|
| count  | no       | page length| Integer     | e.g. 25, 50, 100 |
| offset | no       | startindex parameter for paging| Integer     | default: 0 |
| page   | no       | startPage parameter for paging (if together with startIndex, startIndex will be used)| Integer     | default: 1 |
| cq     | no       | corpus query defining a collection of texts in which the search should be done| String     | e.g. corpusSigle=GOE & creationDate since 1820|
| cutoff | no       | true to limit search results to one page only, false otherwise| Boolean    | default: false |
| fields | no      | only the specified metadata fields names are to be included in the results | String | `@all` returns all fields <br/> multiple fields are separated by comma e.g author,textClass |
| access-rewrite-disabled | no | determine if access rewrite should be disabled. If set true, searching within copyrighted data for unauthenticated users is allowed, but only the public metadata of the results (without text snippets) are included in the response. | boolean     | default = false |
| show-tokens | no       | determine if the match snippets should be shown as tokens in the results | boolean     | default: false |
| show-snippet | no       | determine if the match snippets should be shown | boolean     | default: true |
| engine | no       | determine which search engine should be used. See [Search via Network Endpoint](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-via-Network-Endpoint). Network is currently not available. | String     | `lucene` (default), `network` |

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

```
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
      "ID",
      "UID",
      "textSigle",
      "corpusID",
      "author",
      "title",
      "subTitle",
      "textClass",
      "pubPlace",
      "pubDate",
      "availability",
      "layerInfos",
      "docSigle",
      "corpusSigle"
    ],
    "version": "0.64.5",
    "benchmark": "1.073475922 s",
    "totalResources": 136830,
    "totalResults": 264435,
    "serialQuery": "SpanMultiTermQueryWrapper(tokens:/s:Wasser/)",
    "itemsPerPage": 25
  },
  "query": {
    "@type": "koral:token",
    "wrap": {
      "@type": "koral:term",
      "match": "match:eq",
      "type": "type:regex",
      "layer": "orth",
      "key": "Wasser",
      "foundry": "opennlp",
      "rewrites": [
        {
          "@type": "koral:rewrite",
          "src": "Kustvakt",
          "editor": "Kustvakt",
          "operation": "operation:injection",
          "scope": "foundry",
          "_comment": "Default foundry has been added."
        }
      ]
    }
  },
  "collection": {
    "@type": "koral:doc",
    "match": "match:eq",
    "type": "type:regex",
    "value": "CC.*",
    "key": "availability",
    "rewrites": [
      {
        "@type": "koral:rewrite",
        "src": "Kustvakt",
        "editor": "Kustvakt",
        "operation": "operation:injection",
        "_comment": "Free corpus access policy has been added."
      }
    ]
  },
  "matches": [
    {
      "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
      "meta": {},
      "hasSnippet": true,
      "hasTokens": false,
      "matchID": "match-WUD17/D96/99578-p1829-1830x_3Ele4W8k68ffVSDzGB1K-MGTBhZUdCdBNPWdiqk6x9M",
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
      "snippet": "<span class=\"context-left\"><span class=\"more\"></span>Handelshafen bildet ein Kopfbau, der im </span><span class=\"match\"><mark>Wasser</mark></span><span class=\"context-right\"> steht. Er bildet einen markanten Abschluss<span class=\"more\"></span></span>",
      "fields": [
        {
          "@type": "koral:field",
          "key": "ID"
        },
        {
          "@type": "koral:field",
          "key": "textSigle",
          "type": "type:string",
          "value": "WUD17/D96/99578"
        },
        {
          "@type": "koral:field",
          "key": "corpusID"
        },
        {
          "@type": "koral:field",
          "key": "author",
          "type": "type:text",
          "value": "Dr. Karl-Heinz Hochhaus, u.a."
        },
        {
          "@type": "koral:field",
          "key": "title",
          "type": "type:text",
          "value": "Benutzer Diskussion:Dr. Karl-Heinz Hochhaus/Archiv"
        },
        {
          "@type": "koral:field",
          "key": "subTitle"
        },
        {
          "@type": "koral:field",
          "key": "textClass",
          "type": "type:keywords",
          "value": [
            "staat-gesellschaft",
            "biographien-interviews"
          ]
        },
        {
          "@type": "koral:field",
          "key": "pubPlace",
          "type": "type:string",
          "value": "URL:http://de.wikipedia.org"
        },
        {
          "@type": "koral:field",
          "key": "pubDate",
          "type": "type:date",
          "value": "2017-07-01"
        },
        {
          "@type": "koral:field",
          "key": "availability",
          "type": "type:string",
          "value": "CC-BY-SA"
        },
        {
          "@type": "koral:field",
          "key": "layerInfos",
          "type": "type:store",
          "value": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens"
        },
        {
          "@type": "koral:field",
          "key": "docSigle",
          "type": "type:string",
          "value": "WUD17/D96"
        },
        {
          "@type": "koral:field",
          "key": "corpusSigle",
          "type": "type:string",
          "value": "WUD17"
        }
      ],
      "textSigle": "WUD17/D96/99578",
      "author": "Dr. Karl-Heinz Hochhaus, u.a.",
      "title": "Benutzer Diskussion:Dr. Karl-Heinz Hochhaus/Archiv",
      "textClass": "staat-gesellschaft biographien-interviews",
      "pubPlace": "URL:http://de.wikipedia.org",
      "pubDate": "2017-07-01",
      "availability": "CC-BY-SA",
      "layerInfos": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens",
      "docSigle": "WUD17/D96",
      "corpusSigle": "WUD17"
    },
        ... 
    ]
}

```

 