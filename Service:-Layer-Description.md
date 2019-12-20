### ** WARNING: This service is experimental and may change without any notice.

_Returns descriptions of all supported annotation layers._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/annotation/layers_

## Examples
**Request**

<pre>
http://localhost:8089/api/v1.0/annotation/layers
</pre>

**Response**
<pre>
[
    {
        "id": 1,
        "code": "base/s",
        "layer": "s",
        "foundry": "base",
        "description": "Base structure layer"
    },
    {
        "id": 2,
        "code": "dereko/s",
        "layer": "s",
        "foundry": "dereko",
        "description": "DeReKo structure layer"
    },
    {
        "id": 3,
        "code": "cnx/c",
        "layer": "c",
        "foundry": "cnx",
        "description": "Connexor constituency layer"
    }
]
</pre>
