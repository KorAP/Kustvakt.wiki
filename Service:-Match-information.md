_Returns annotation data of a specified match_

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/corpus/{corpusId}/{docId}/{textId}/{matchId}/matchInfo_

## Parameters

**Path parameters:**

| name | required | description | type | example | 
| :--- | :------- | :---------- | :--- | :------ | 
| corpusId | yes | corpus id | String | GOE | 
| docId | yes | document id | String | AGA | 
| textId | yes | text id | String | 01784 | 
| matchId | yes | match id | String | p4145-4146 | 

**Header Parameter (Optional):**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | Bearer, Api           | Api token from [get authentication token](https://github.com/KorAP/Kustvakt/wiki/Service:-Get-Authentication-Token) service | 

**Query Parameters:**

| Name   | Required  | Description | Type       | Value     |
| :----- | :-------- | :-----------| :--------- | :-------- |
| foundry | yes      | a list of foundries of the match | String, List&lt;String&gt; | match all available foundries, e.g. <br> foundry=tt <br> foundry=corenlp&foundry=tt|
| layer   | no       | a list of layers of the match| String, List&lt;String&gt;   | e.g. layer=p <br> layer=p&layer=l |
| span    | no       | determiner to retrieve with spans or not| bBoolean     | default: false |


## Examples

**Request example:**
<pre>
http://localhost:8089/api/search?q=Wasser&ql=poliqarp
</pre>

**Request example:**

<pre>
http://localhost:8089/api/corpus/GOE/AGA/01784/p4145-4146/matchInfo?foundry=opennlp
</pre>

**Output example:**
<pre>
{
    "@context": "http://korap.ids-mannheim.de/ns/KoralQuery/v0.3/context.jsonld",
    "meta": {"version": "Krill-0.55.9"},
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
    "startMore": false,
    "endMore": false,
    "license": "CC-BY-SA",
    "snippet": "&lt;span class=\"context-left\"&gt;&lt;\/span&gt;&lt;span class=
       \"match\"&gt;&lt;span title=\"opennlp/p:PPER\"&gt;es&lt;\/span&gt; &lt;span 
        title=\"opennlp/p:VAFIN\"&gt;war&lt;\/span&gt; &lt;span title=\"opennlp/p:ART\"&gt;
        ein&lt;\/span&gt; &lt;span title=\"opennlp/p:ADJA\"&gt;ärgerlicher&lt;\/span&gt; 
        &lt;span title=\"opennlp/p:NN\"&gt;Anblick&lt;\/span&gt;; &lt;span title=
        \"opennlp/p:ART\"&gt;die&lt;\/span&gt; &lt;span title=\"opennlp/p:NN\"&gt;Fallbrücke
        &lt;\/span&gt; &lt;span title=\"opennlp/p:VVFIN\"&gt;reichte&lt;\/span&gt; 
        &lt;span title=\"opennlp/p:PTKNEG\"&gt;nicht&lt;\/span&gt; &lt;span title=
        \"opennlp/p:APPR\"&gt;bis&lt;\/span&gt; &lt;span title=\"opennlp/p:APPRART\"&gt;
        ans&lt;\/span&gt; &lt;span title=\"opennlp/p:ADJA\"&gt;trockene&lt;\/span&gt; 
        &lt;span title=\"opennlp/p:NN\"&gt;Land&lt;\/span&gt;, &lt;span title=
        \"opennlp/p:ART\"&gt;die&lt;\/span&gt; &lt;span title=\"opennlp/p:ADJA\"&gt;
        kleine&lt;\/span&gt; &lt;span title=\"opennlp/p:NN\"&gt;Garnison&lt;\/span&gt; 
        &lt;span title=\"opennlp/p:VVFIN\"&gt;mußte&lt;\/span&gt; &lt;span title=
        \"opennlp/p:PROAV\"&gt;daher&lt;\/span&gt; &lt;span title=\"opennlp/p:ADV\"&gt;
        erst&lt;\/span&gt; &lt;span title=\"opennlp/p:APPRART\"&gt;durchs&lt;\/span&gt; 
        &lt;mark&gt;&lt;span title=\"opennlp/p:NN\"&gt;Wasser&lt;\/span&gt;&lt;\/mark&gt; 
        &lt;span title=\"opennlp/p:VVFIN\"&gt;waten&lt;\/span&gt;, &lt;span title=
        \"opennlp/p:KOUS\"&gt;bis&lt;\/span&gt; &lt;span title=\"opennlp/p:PPER\"&gt;sie
        &lt;\/span&gt; &lt;span title=\"opennlp/p:ART\"&gt;den&lt;\/span&gt; &lt;span 
        title=\"opennlp/p:NN\"&gt;Kreis&lt;\/span&gt; &lt;span title=\"opennlp/p:PPOSAT\"
        &gt;ihrer&lt;\/span&gt; &lt;span title=\"opennlp/p:NN\"&gt;Gegner&lt;\/span&gt; 
        &lt;span title=\"opennlp/p:VVFIN\"&gt;erreichten&lt;\/span&gt;&lt;\/span&gt;
        &lt;span class=\"context-right\"&gt;&lt;\/span&gt;",
    "matchID": "match-GOE/AGA/01784-p4125-4154",
    "pubDate": "1982",
    "context": {
        "left": [
            "token",
            0
        ],
        "right": [
            "token",
            0
        ]
    }
}
</pre>