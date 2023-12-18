### ** WARNING: This service is experimental and may change without any notice.

_Retrieves metadata of an article by using text sigle consisting of corpus Id, document Id and text Id separated by slash, e.g. `WUD17/E97/83448`._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/corpus/{textSigle}_

## Parameters
**Header Parameter (Optional)**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | no       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

<br />

**Path Parameters**

| Name          | Required  | Description           | Type      | Example     |
| :------------ | :-------- | :-------------------- | :-------- |:----------- |
| textSigle     | yes       | The identifier of an article consisting of corpus Id, document Id and text Id separated by slash| String | WUD17/E97/83448 | 



## Examples

**Request**
```
http://localhost:8089/api/v1.0/corpus/WUD17/E97/83448
```

**Request with cURL**
```
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MT' 
     'http://localhost:8089/api/v1.0/corpus/WUD17/E97/83448'
```


**Output example:**
```
{
  "messages": [
    [
      "Response format is temporary"
    ]
  ],
  "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
  "meta": {},
  "editor": "data:,wikipedia.org",
  "textSigle": "WUD17/E97/83448",
  "author": "Escadrille 3S, u.a.",
  "docSigle": "WUD17/E97",
  "language": "de",
  "textTypeArt": "Benutzerdiskussion",
  "docTitle": "Wikipedia, Benutzerdiskussionen mit Anfangsbuchstabe E, Teil 97",
  "textType": "Benutzerdiskussionen",
  "availability": "CC-BY-SA",
  "title": "Benutzer Diskussion:Escadrille 3S/Schmierblatt/Seewerk 03 Stand vor Verschiebung",
  "foundries": "corenlp corenlp/constituency corenlp/morpho corenlp/sentences dereko dereko/structure dereko/structure/base-sentences-paragraphs-pagebreaks malt malt/dependency marmot marmot/morpho opennlp opennlp/morpho opennlp/sentences treetagger treetagger/morpho",
  "creationDate": "2017-02-18",
  "pubDate": "2017-07-01",
  "reference": "data:,Benutzer Diskussion:Escadrille 3S/Schmierblatt/Seewerk 03 Stand vor Verschiebung, In: Wikipedia - URL:http://de.wikipedia.org/wiki/Benutzer_Diskussion:Escadrille_3S/Schmierblatt/Seewerk_03_Stand_vor_Verschiebung: Wikipedia, 2017",
  "textClass": "staat-gesellschaft biographien-interviews",
  "tokenSource": "base#tokens",
  "publisher": "data:,Wikipedia",
  "layerInfos": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens",
  "pubPlace": "URL:http://de.wikipedia.org",
  "corpusSigle": "WUD17",
  "corpusEditor": "data:,wikipedia.org",
  "corpusTitle": "Wikipedia",
  "document": {
    "@type": "koral:document",
    "fields": [
      {
        "@type": "koral:field",
        "key": "externalLink",
        "type": "type:attachement",
        "value": "data:application/x.korap-link;title=Wikipedia,http://de.wikipedia.org/wiki/Benutzer_Diskussion:Escadrille_3S/Schmierblatt/Seewerk_03_Stand_vor_Verschiebung"
      },
      {
        "@type": "koral:field",
        "key": "docSigle",
        "type": "type:string",
        "value": "WUD17/E97"
      },
      {
        "@type": "koral:field",
        "key": "language",
        "type": "type:string",
        "value": "de"
      },
      {
        "@type": "koral:field",
        "key": "textTypeArt",
        "type": "type:string",
        "value": "Benutzerdiskussion"
      },
      {
        "@type": "koral:field",
        "key": "docTitle",
        "type": "type:text",
        "value": "Wikipedia, Benutzerdiskussionen mit Anfangsbuchstabe E, Teil 97"
      },
      {
        "@type": "koral:field",
        "key": "availability",
        "type": "type:string",
        "value": "CC-BY-SA"
      },
      {
        "@type": "koral:field",
        "key": "title",
        "type": "type:text",
        "value": "Benutzer Diskussion:Escadrille 3S/Schmierblatt/Seewerk 03 Stand vor Verschiebung"
      },
      {
        "@type": "koral:field",
        "key": "reference",
        "type": "type:attachement",
        "value": "data:,Benutzer Diskussion:Escadrille 3S/Schmierblatt/Seewerk 03 Stand vor Verschiebung, In: Wikipedia - URL:http://de.wikipedia.org/wiki/Benutzer_Diskussion:Escadrille_3S/Schmierblatt/Seewerk_03_Stand_vor_Verschiebung: Wikipedia, 2017"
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
        "key": "indexCreationDate",
        "type": "type:date",
        "value": "2019-02-27"
      },
      {
        "@type": "koral:field",
        "key": "layerInfos",
        "type": "type:store",
        "value": "corenlp/c=spans corenlp/p=tokens corenlp/s=spans dereko/s=spans malt/d=rels marmot/m=tokens marmot/p=tokens opennlp/p=tokens opennlp/s=spans tt/l=tokens tt/p=tokens"
      },
      {
        "@type": "koral:field",
        "key": "pubPlace",
        "type": "type:string",
        "value": "URL:http://de.wikipedia.org"
      },
      {
        "@type": "koral:field",
        "key": "corpusSigle",
        "type": "type:string",
        "value": "WUD17"
      },
      {
        "@type": "koral:field",
        "key": "corpusEditor",
        "type": "type:attachement",
        "value": "data:,wikipedia.org"
      },
      {
        "@type": "koral:field",
        "key": "editor",
        "type": "type:attachement",
        "value": "data:,wikipedia.org"
      },
      {
        "@type": "koral:field",
        "key": "textSigle",
        "type": "type:string",
        "value": "WUD17/E97/83448"
      },
      {
        "@type": "koral:field",
        "key": "author",
        "type": "type:text",
        "value": "Escadrille 3S, u.a."
      },
      {
        "@type": "koral:field",
        "key": "textType",
        "type": "type:string",
        "value": "Benutzerdiskussionen"
      },
      {
        "@type": "koral:field",
        "key": "foundries",
        "type": "type:keywords",
        "value": [
          "corenlp",
          "corenlp/constituency",
          "corenlp/morpho",
          "corenlp/sentences",
          "dereko",
          "dereko/structure",
          "dereko/structure/base-sentences-paragraphs-pagebreaks",
          "malt",
          "malt/dependency",
          "marmot",
          "marmot/morpho",
          "opennlp",
          "opennlp/morpho",
          "opennlp/sentences",
          "treetagger",
          "treetagger/morpho"
        ]
      },
      {
        "@type": "koral:field",
        "key": "creationDate",
        "type": "type:date",
        "value": "2017-02-18"
      },
      {
        "@type": "koral:field",
        "key": "pubDate",
        "type": "type:date",
        "value": "2017-07-01"
      },
      {
        "@type": "koral:field",
        "key": "tokenSource",
        "type": "type:store",
        "value": "base#tokens"
      },
      {
        "@type": "koral:field",
        "key": "indexLastModified",
        "type": "type:date",
        "value": "2019-02-27"
      },
      {
        "@type": "koral:field",
        "key": "publisher",
        "type": "type:attachement",
        "value": "data:,Wikipedia"
      },
      {
        "@type": "koral:field",
        "key": "corpusTitle",
        "type": "type:text",
        "value": "Wikipedia"
      }
    ]
  }
}
```