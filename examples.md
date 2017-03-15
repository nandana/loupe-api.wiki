## Curl Examples
Here are a set of curl commands for testing the methods of the Loupe API.

***

* Profile operation - Returns the profile information for a given RDF source.

> `curl -X POST --header 'Content-Type: application/json' --header 'Accept: text/turtle' -d '{ \ `
>     `"options``": { \ `
>     `"complete": false, \ `
>     `"languagePartitions": false, \ `
>     `"propertySets": false, \ `
>      `"summary": true, \ `
>      `"valueDistributions": false, \ `
>      `"vocabUsage": false \ `
>    `}, \ ```
>    `"presist": false, \ `
>    `"source": { \ `
>      `"namedGraph": "http://mappingpedia.linkeddata.es/graph/mappings", \ `
>      `"sparqlEndpoint": "http://mappingpedia.linkeddata.es/sparql/" \ `
>    `} \ `
>   `}' 'http://api.loupe.linkeddata.es/loupe/profile'`


***

* Search operation - Returns a list of dataset profile results based on the search criteria

 curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{ \ `
    `"from": "2016-02-07", \ `
    `"source": { \ `
      `"sparqlEndpoint": "http://mappingpedia.linkeddata.es/sparql/" \ `
    `}, \ `
    `"to": "2018-02-07" \ `
  `}' 'http://api.loupe.linkeddata.es/loupe/search'


***

* List namedgraphs operation - Returns a list of namedgraphs found in an SPARQL endpoin

> curl -X GET --header 'Accept: application/json' 'http://api.loupe.linkeddata.es/loupe/namedgraphs?endpoint=http%3A%2F%2Fmappingpedia.linkeddata.es%2Fsparql%2F'

