_Returns descriptions of all foundries._

**Available in:** full version

**Method:** POST

**Service URL:** _root/annotation/description_

## Parameters
**Request body:** JSON with the following attributes:

| Name   | Required  | Description        | Example     |
| :----- | :-------- | :----------------- | :-------- |
| codes  | yes       | foundry/layer codes| opennlp </br> opennlp/* <br/> opennlp/p|
| language  | no     | 2-letter language code determining the language of the description attribute in the foundry and layer objects| en (default) <br/> de|




## Examples

**Request example with cURL:**
<pre>
curl -H "Content-Type: application/json" 
"http://localhost:8089/api/annotation/description" 
--data '{"codes":["opennlp/*"], "language":"en" }'
</pre>

**Output example**
<pre>
[
    {
        "code": "opennlp",
        "description": "OpenNLP",
        "layers": [
            {
                "id": "p",
                "description": "Part of speech",
                "tags": {
                    "ADJA": "Attributive Adjective",
                    "ADV" : "Adverb",
                    "ART" : "Determiner"
                }
            },
            {
                "id": "s",
                "description": "Structure",
                "tags": {
                    "s": "Sentence",
                    "p": "Paragraph"
                }
            }
        ]
    },
    {
        "id": "dereko",
        "description": "DeReKo",
        "layers": [{
            "id": "s",
            "description": "Structure",
            "tags": {"s": "Sentence"}
        }]
    }
]
</pre>

