## Curl Examples
Here are a set of curl commands for testing the methods of the Loupe API.

***

* Profile operation - Returns the profile information for a given RDF source.

Single line:
```bash
curl -v -X POST --header 'Content-Type: application/json' --header 'Accept: text/turtle' -d '{ "options": { "complete": false, "languagePartitions": false, "summary": true,  "valueDistributions": false, "vocabUsage": false },  "presist": false, "source": { "namedGraph": "http://3cixty.com/cotedazur/crt", "sparqlEndpoint": "http://3cixty.eurecom.fr/sparql" } }' 'http://api.loupe.linkeddata.es/loupe/profile'
```

Expanded:
```bash
curl -v -X POST --header 'Content-Type: application/json' --header 'Accept: text/turtle' -d '{  
   "options": {  
     "complete": false,  
     "languagePartitions": false,  
     "summary": true,  
     "valueDistributions": false,  
     "vocabUsage": false  
   },  
   "presist": false,  
   "source": {  
     "namedGraph": "http://3cixty.com/cotedazur/crt",  
     "sparqlEndpoint": "http://3cixty.eurecom.fr/sparql"  
   }  
 }' 'http://api.loupe.linkeddata.es/loupe/profile'
```

***

* Search operation - Returns a list of dataset profile results based on the search criteria

Single line:
```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"from": "2016-02-07", "source": { "namedGraph": "http://3cixty.com/cotedazur/crt", "sparqlEndpoint": "http://3cixty.eurecom.fr/sparql" }, "to": "2018-02-07" }' 'http://api.loupe.linkeddata.es/loupe/search'
```

Expanded:
```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{ \ 
   "from": "2016-02-07", \ 
   "source": { \ 
     "namedGraph": "http://3cixty.com/cotedazur/crt", \ 
     "sparqlEndpoint": "http://3cixty.eurecom.fr/sparql" \ 
   }, \ 
   "to": "2018-02-07" \ 
 }' 'http://api.loupe.linkeddata.es/loupe/search'
```

***

* List namedgraphs operation - Returns a list of namedgraphs found in an SPARQL endpoin

```bash
curl -X GET --header 'Accept: application/json' 'http://api.loupe.linkeddata.es/loupe/namedgraphs?endpoint=http%3A%2F%2Fmappingpedia.linkeddata.es%2Fsparql%2F'
```
