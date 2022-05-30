_This service is integrated within the [Search](https://github.com/KorAP/Kustvakt/wiki/Service:-Search-GET) service and can be used by setting the query parameter `engine=network`, thus the search will be sent to a search engine at a network endpoint._

_Before starting a Kustvakt server, the network endpoint URL must be set in the kustvakt configuration file (kustvakt.conf). For example:_
```
network.endpoint.url=http://localhost:1080/searchEndpoint
```
_During a search request, the Koral query of the given query string will be sent to the specified network endpoint URL. Kustvakt will then show the results returned from the search engine running at this network endpoint URL._


### ** WARNING: **

* This service is experimental and may change without any notice.
* The _rewrites_ format is experimental and may change without any notice.</li>
* The overall _response_ format is temporary and will be changed once it has been specified in the [KoralQuery documentation](http://korap.github.io/Koral/#response-type).</li>

## Example

**Request**

```
http://localhost:8089/api/v1.0/search?q=Feuer&ql=poliqarp&engine=network
```


 