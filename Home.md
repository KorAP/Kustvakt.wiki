# Welcome to Kustvakt Wiki

To install and run Kustvakt, please read the description in the [main page](https://github.com/KorAP/Kustvakt) or [readme](https://github.com/KorAP/Kustvakt/blob/master/README.md).

### Web-Services

All Kustvakt web-services return responses in JSON. The services are listed on the menu on the left.

### Root Service URI

Kustvakt maintains API versioning by including the API version in the service URI. The root service URI with API version has the following format: 

<pre>
http://[host]:[port]/api/[version]
</pre>

**Default**
<pre>
http://localhost:8089/api/v1.0
</pre>

Host, port and version can be defined in kustvakt.conf.

**Example**
<pre>
server.port=8089
server.host=localhost

current.api.version=v1.0
</pre>

Kustvakt can support multiple API versions. In the config file, these versions must be separated by an empty space.

<pre>
supported.api.version=v1.0 v0.1
</pre>

### Running Kustvakt Server in an IDE

In an IDE, you can run ```KustvaktLiteServer``` or ```KustvaktServer``` as a normal Java application.