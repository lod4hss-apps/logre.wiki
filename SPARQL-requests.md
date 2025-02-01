### List all classes used in the default graph of an endpoint

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?uri ?label
WHERE { 
    ?subject a ?uri .
    ?uri rdfs:label ?label .
}
```

### Search entities

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?uri ?label ?cls ?class_label
WHERE {
    ?uri a ?cls .
    ?uri rdfs:label ?label .
    FILTER(CONTAINS(LCASE(?label), 'daniel peter')) .
    ?cls rdfs:label ?class_label .
}
LIMIT 20
```

### Search entities of a given class

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?uri ?label ?cls ?class_label
WHERE {
    ?uri a <https://ontome.net/ontology/c21> .
    ?uri rdfs:label ?label .
    FILTER(CONTAINS(LCASE(?label), 'daniel peter')) .
    <https://ontome.net/ontology/c21> rdfs:label ?class_label .
}
LIMIT 20
```

### List all triples of an entity

```SPARQL
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?subject ?subject_label ?subject_class ?subject_class_label ?predicate ?predicate_label ?object ?object_label ?object_class ?object_class_label (isLiteral(?object) as ?object_literal)
WHERE {
    {
        <http://geovistory.org/resource/i10336093> ?predicate ?object . 
        optional { <http://geovistory.org/resource/i10336093> rdfs:label ?subject_label . }
        optional { 
            <http://geovistory.org/resource/i10336093> a ?subject_class .
            optional {
                ?subject_class rdfs:label ?subject_class_label .
            }
        }
        optional { ?predicate rdfs:label ?predicate_label . }
        optional { ?object rdfs:label ?object_label . }
        optional { 
            ?object a ?object_class .
            optional {
                ?object_class rdfs:label ?object_class_label .
            }
        }
    }
    UNION
    {
        ?subject ?predicate <http://geovistory.org/resource/i10336093> . 
        optional { ?subject rdfs:label ?subject_label . }
        optional { 
            ?subject a ?subject_class .
            optional {
                ?subject_class rdfs:label ?subject_class_label .
            }
        }
        optional { ?predicate rdfs:label ?predicate_label . }
        optional { <http://geovistory.org/resource/i10336093> rdfs:label ?object_label . }
        optional { 
            <http://geovistory.org/resource/i10336093> a ?object_class .
            optional {
                ?object_class rdfs:label ?object_class_label .
            }
        }
    }
}
ORDER BY ASC(?predicate)
```

### List all graph on a dataset


#### Essential query

```SPARQL
SELECT DISTINCT ?uri ?name
WHERE {
    GRAPH ?uri {
        ?s ?p ?o
    }
  OPTIONAL {?uri rdfs:label ?name .}
}
```


#### Query with number of triples per graph

This should be used, in order to provide the user with some basic information

```SPARQL
SELECT ?g  ?name ?number
WHERE
{
  {SELECT ?g ?name (COUNT(*) as ?number) 
 WHERE {
    GRAPH ?g { ?s ?p ?o 
    }
    OPTIONAL {?g rdfs:label ?name .}
 }
 GROUP BY ?g  ?name}
UNION
{SELECT (COUNT(*) as ?number) ('DEFAULT' as ?name) 
 WHERE {
   { ?s ?p ?o 
    }
 }
 }
}
```

#### Query with number of triples per graph and calculated last part of graph URI

This should be done in Python: IF label THEN label ELSE last_part_of_uri

```SPARQL
SELECT ?g  ?last_part ?name ?number
WHERE
{
  {SELECT ?g ?name (COUNT(*) as ?number) 
 WHERE {
    GRAPH ?g { ?s ?p ?o 
    }
    OPTIONAL {?g rdfs:label ?name .}
 }
 GROUP BY ?g  ?name}
UNION
{SELECT (COUNT(*) as ?number) ('DEFAULT' as ?name) 
 WHERE {
   { ?s ?p ?o 
    }
 }
 }
BIND (replace(str(?g), "^(.*)(\\/)", "") as ?last_part)  
}
```


#### Requête actuelle non correcte, à remplacer:
```SPARQL
SELECT DISTINCT ?name ?uri
WHERE {
    GRAPH ?uri {
        ?uri rdfs:label ?name .
    }
}
```
