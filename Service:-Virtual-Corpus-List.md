### ** WARNING: This service is experimental and may change without any notice.

_Lists all virtual corpora (VC) available to the authenticated user including PRIVATE VC created by the user, SYSTEM VC defined by system-admins, and PROJECT VC available to user-groups, wherein the user is a member of. The list can be filtered to show only SYSTEM VC or VC owned by the user._

**Available in:** full version

**Method:** GET

**Service URL:** _root/vc_

## Parameters
**Header Parameter**

| Name          | Required  | Authentication scheme | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| Authorization | yes       | HTTP authentication with scheme: Bearer | OAuth2 access token | 

**Query Parameter**

| Name          | Required  | Description           | Value     |
| :------------ | :-------- | :-------------------- | :-------- |
| filter-by     | no       | Filters the virtual corpus available to the authenticated user. <br> `system` only shows corpora created by system. <br> `own` only shows corpora created by the authenticated user. <br> `empty` (default) shows all corpora available to the authenticated user. | emtpy (default) <br> system <br> own |

## Examples

**Listing all available virtual corpora for the authenticated user (dory)**
<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O' 
      http://localhost:8089/api/v1.0/vc
</pre>


**Output example**
<pre>
[
    {
        "id": 1,
        "name": "dory-vc",
        "type": "private",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "FREE",
        "createdBy": "dory",
        "numberOfDoc": 5,
        "numberOfParagraphs": 124,
        "numberOfSentences": 3835,
        "numberOfTokens": 108557,
        "koralQuery": "{"collection": { "@type": "koral:docGroup", 
           "operands": [ { "@type": "koral:doc", "key": "corpusSigle", 
           "match": "match:eq", "value": "GOE" }, { "@type": 
           "koral:doc", "key": "creationDate", "match": "match:geq", 
           "type": "type:date", "value": "1820" } ], "operation": 
           "operation:and" }}"
    },
    {
        "id": 2,
        "name": "group-vc",
        "type": "project",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "PUB",
        "createdBy": "dory",
        "numberOfDoc": 4,
        "numberOfParagraphs": 283,
        "numberOfSentences": 14027,
        "numberOfTokens": 386440,
        "koralQuery": "{"collection": { "@type": "koral:docGroup", 
           "operands": [ { "@type": "koral:doc", "key": "corpusSigle", 
           "match": "match:eq", "value": "GOE" }, { "@type": 
           "koral:doc", "key": "creationDate", "match": "match:leq", 
           "type": "type:date", "value": "1810" } ], "operation": 
           "operation:and" }}"
    },
    {
        "id": 3,
        "name": "system-vc",
        "type": "system",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "ALL",
        "createdBy": "system",
        "numberOfDoc": 11,
        "numberOfParagraphs": 772,
        "numberOfSentences": 25074,
        "numberOfTokens": 665842,
        "koralQuery": "{"collection":{"@type":"koral:doc","value":"GOE",
           "match":"match:eq","key":"corpusSigle"}}"
    },
    {
        "id": 4,
        "name": "published-vc",
        "type": "published",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "ALL",
        "createdBy": "marlin",
        "numberOfDoc": 11,
        "numberOfParagraphs": 772,
        "numberOfSentences": 25074,
        "numberOfTokens": 665842,
        "koralQuery": "{"collection":{"@type":"koral:doc","value":"GOE",
           "match":"match:eq","key":"corpusSigle"}}"
    }
]
</pre>


**Filtering list to show owned virtual corpora only**

<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O' 
      http://localhost:8089/api/v1.0/vc?filter-by=own
</pre>

**Output example**

<pre>
[
    {
        "id": 1,
        "name": "dory-vc",
        "type": "private",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "FREE",
        "createdBy": "dory",
        "numberOfDoc": 5,
        "numberOfParagraphs": 124,
        "numberOfSentences": 3835,
        "numberOfTokens": 108557,
        "koralQuery": "{"collection": { "@type": "koral:docGroup", 
           "operands": [ { "@type": "koral:doc", "key": "corpusSigle", 
           "match": "match:eq", "value": "GOE" }, { "@type": 
           "koral:doc", "key": "creationDate", "match": "match:geq", 
           "type": "type:date", "value": "1820" } ], "operation": 
           "operation:and" }}"
    },
    {
        "id": 2,
        "name": "group-vc",
        "type": "project",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "PUB",
        "createdBy": "dory",
        "numberOfDoc": 4,
        "numberOfParagraphs": 283,
        "numberOfSentences": 14027,
        "numberOfTokens": 386440,
        "koralQuery": "{"collection": { "@type": "koral:docGroup", 
           "operands": [ { "@type": "koral:doc", "key": "corpusSigle", 
           "match": "match:eq", "value": "GOE" }, { "@type": 
           "koral:doc", "key": "creationDate", "match": "match:leq", 
           "type": "type:date", "value": "1810" } ], "operation": 
           "operation:and" }}"
    }
]

</pre>

**Filtering list to show system virtual corpora only**

<pre>
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTM1MzI3O' 
      http://localhost:8089/api/v1.0/vc?filter-by=system
</pre>

**Output example**

<pre>
[
   {
        "id": 3,
        "name": "system-vc",
        "type": "system",
        "status": "experimental",
        "description": "test vc",
        "requiredAccess": "ALL",
        "createdBy": "system",
        "numberOfDoc": 11,
        "numberOfParagraphs": 772,
        "numberOfSentences": 25074,
        "numberOfTokens": 665842,
        "koralQuery": "{"collection":{"@type":"koral:doc","value":"GOE",
           "match":"match:eq","key":"corpusSigle"}}"
    }
]
</pre>