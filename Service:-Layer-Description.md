_Returns descriptions of all supported annotation layers._

**Available in:** lite and full version

**Method:** GET

**Service URL:** _root/annotation/layers_

## Examples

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
