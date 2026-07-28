### ** WARNING: This service is experimental and may change without any notice.

_Returns annotation data of a specified match. The annotations are represented in HTML using span elements._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/corpus/{corpus_id}/{doc_id}/{text_id}/{match_id}_

## Parameters

**Path parameters**

| name | required | description | type | example | 
| :--- | :------- | :---------- | :--- | :------ | 
| corpus_id | yes | corpus id | String | GOE | 
| doc_id | yes | document id | String | AGA | 
| text_id | yes | text id | String | 01784 | 
| match_id | yes | match id describes the location of a match/hit in a text. | String | p4145-4146 | 

<br />

**Header Parameter (Optional)**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | no       | HTTP authentication with schemes: Bearer          | OAuth2 access token | 

<br />

**Query Parameters**

| Name   | Required  | Description | Type       | Examples     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| foundry | yes      | a list of foundries of the match | String, List&lt;String&gt; | foundry=* (match all available foundries) <br> foundry=tt <br> foundry=corenlp&foundry=tt|
| layer   | no       | a list of layers of the match| String, List&lt;String&gt;   | layer=p <br> layer=p&layer=l |
| spans    | no       | determiner to retrieve annotation spans of tree structures, e.g. constituents, default: false | Boolean     | false |
| show-snippet 	| no 	| determine if the match snippets should be shown 	|boolean 	| default: true |
| show-tokens | no       | determine if the match should be shown as tokens | boolean     | default: false |



## Examples

**Request**
```
curl 'http://localhost:8089/api/v1.0/search?q=Wasser&ql=poliqarp'
```

```
curl 'http://localhost:8089/api/v1.0/corpus/GOE/AGA/01784/p4145-4146?foundry=opennlp'
```

Using authentication token
```
curl -H 'Authorization: Bearer d4f57fd6b933bb79556abfa23b0e6170' 
        'http://localhost:8089/api/v1.0/corpus/GOE/AGA/01784/p4145-4146?foundry=opennlp'
```


**Response**
```{
  "@context" : "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
  "meta" : {
    "version" : "Krill-0.66"
  },
  "hasSnippet" : true,
  "hasTokens" : true,
  "matchID" : "match-GOE/AGA/01784-p4145-4146",
  "context" : {
    "left" : [ "token", 0 ],
    "right" : [ "token", 0 ]
  },
  "snippet" : "<span class=\"context-left\"></span><span class=\"match\"><span title=\"opennlp/p:PPER\">es</span> <span title=\"opennlp/p:VAFIN\">war</span> <span title=\"opennlp/p:ART\">ein</span> <span title=\"opennlp/p:ADJA\">ärgerlicher</span> <span title=\"opennlp/p:NN\">Anblick</span>; <span title=\"opennlp/p:ART\">die</span> <span title=\"opennlp/p:NN\">Fallbrücke</span> <span title=\"opennlp/p:VVFIN\">reichte</span> <span title=\"opennlp/p:PTKNEG\">nicht</span> <span title=\"opennlp/p:APPR\">bis</span> <span title=\"opennlp/p:APPRART\">ans</span> <span title=\"opennlp/p:ADJA\">trockene</span> <span title=\"opennlp/p:NN\">Land</span>, <span title=\"opennlp/p:ART\">die</span> <span title=\"opennlp/p:ADJA\">kleine</span> <span title=\"opennlp/p:NN\">Garnison</span> <span title=\"opennlp/p:VVFIN\">mußte</span> <span title=\"opennlp/p:PROAV\">daher</span> <span title=\"opennlp/p:ADV\">erst</span> <span title=\"opennlp/p:APPRART\">durchs</span> <mark><span title=\"opennlp/p:NN\">Wasser</span></mark> <span title=\"opennlp/p:VVFIN\">waten</span>, <span title=\"opennlp/p:KOUS\">bis</span> <span title=\"opennlp/p:PPER\">sie</span> <span title=\"opennlp/p:ART\">den</span> <span title=\"opennlp/p:NN\">Kreis</span> <span title=\"opennlp/p:PPOSAT\">ihrer</span> <span title=\"opennlp/p:NN\">Gegner</span> <span title=\"opennlp/p:VVFIN\">erreichten</span>.</span><span class=\"context-right\"></span>",
  "tokens" : {
    "match" : [ "es", "war", "ein", "ärgerlicher", "Anblick", "die", "Fallbrücke", "reichte", "nicht", "bis", "ans", "trockene", "Land", "die", "kleine", "Garnison", "mußte", "daher", "erst", "durchs", "Wasser", "waten", "bis", "sie", "den", "Kreis", "ihrer", "Gegner", "erreichten" ]
  },
  "fields" : [ {
    "@type" : "koral:field",
    "key" : "ID"
  }, {
    "@type" : "koral:field",
    "key" : "textSigle",
    "type" : "type:string",
    "value" : "GOE/AGA/01784"
  }, {
    "@type" : "koral:field",
    "key" : "corpusID"
  }, {
    "@type" : "koral:field",
    "key" : "author",
    "type" : "type:text",
    "value" : "Goethe, Johann Wolfgang von"
  }, {
    "@type" : "koral:field",
    "key" : "title",
    "type" : "type:text",
    "value" : "Belagerung von Mainz"
  }, {
    "@type" : "koral:field",
    "key" : "subTitle"
  }, {
    "@type" : "koral:field",
    "key" : "textClass"
  }, {
    "@type" : "koral:field",
    "key" : "pubPlace",
    "type" : "type:string",
    "value" : "München"
  }, {
    "@type" : "koral:field",
    "key" : "pubDate",
    "type" : "type:date",
    "value" : "1982"
  }, {
    "@type" : "koral:field",
    "key" : "availability",
    "type" : "type:string",
    "value" : "CC-BY-SA"
  }, {
    "@type" : "koral:field",
    "key" : "layerInfos",
    "type" : "type:store",
    "value" : "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens"
  }, {
    "@type" : "koral:field",
    "key" : "docSigle",
    "type" : "type:string",
    "value" : "GOE/AGA"
  }, {
    "@type" : "koral:field",
    "key" : "corpusSigle",
    "type" : "type:string",
    "value" : "GOE"
  } ],
  "textSigle" : "GOE/AGA/01784",
  "author" : "Goethe, Johann Wolfgang von",
  "title" : "Belagerung von Mainz",
  "pubPlace" : "München",
  "pubDate" : "1982",
  "availability" : "CC-BY-SA",
  "layerInfos" : "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens",
  "docSigle" : "GOE/AGA",
  "corpusSigle" : "GOE"
}

```