List of used SPARQL requests



### List all classes used in the default graph of an endpoint

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?uri ?label
WHERE { 
    ?subject a ?uri .
    ?uri rdfs:label ?label .
}
```