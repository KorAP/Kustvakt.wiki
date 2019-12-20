### ** WARNING: This service is experimental and may change without any notice.

_Returns descriptions of all foundries._

**Available in:** lite and full version

**Method:** POST

**Service URL:** _root/annotation/description_

## Parameters
**Request body:** 

JSON with the following attributes:

| Name   | Required  | Description        | Example     |
| :----- | :-------- | :----------------- | :-------- |
| codes  | yes       | foundry/layer codes| opennlp </br> opennlp/* <br/> opennlp/p|
| language  | no     | 2-letter language code determining the language of the description attribute in the foundry and layer objects| en (default) <br/> de|

## Examples

**Request with cURL**
<pre>
curl -H "Content-Type: application/json" 
"http://localhost:8089/api/v1.0/annotation/description" 
--data '{"codes":["mate/*"], "language":"en" }'
</pre>

**Response**
<pre>
[{
    "code": "mate",
    "description": "Mate",
    "layers": [
        {
            "code": "m",
            "description": "Morphology",
            "keys": [                
                {
                    "code": "case",
                    "description": "Case",
                    "values": {
                        "*": "Undefined",
                        "acc": "Accusative",
                        "dat": "Dative",
                        "gen": "Genitive",
                        "nom": "Nominative"
                    }
                },
                {
                    "code": "degree",
                    "description": "Degree",
                    "values": {
                        "comp": "Comparative",
                        "pos": "Positive",
                        "sup": "Superative"
                    }
                }               
            ]
        },
        {
            "code": "p",
            "description": "Part-of-Speech",
            "keys": [                
                {
                    "code": "ADJA",
                    "description": "Attributive Adjective"
                },
                {
                    "code": "ADJD",
                    "description": "Predicative Adjective"
                },
                {
                    "code": "ADV",
                    "description": "Adverb"
                }
            ]
        }
    ]
}]
</pre>

