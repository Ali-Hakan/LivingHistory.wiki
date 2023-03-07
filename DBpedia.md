DBpedia is a crowd-sourced community effort to extract structured information from Wikipedia and make it available on the web. It provides a vast amount of structured data in RDF format, covering various domains such as people, places, organizations, and many others. DBpedia is a central part of the Linked Open Data cloud and is used by many applications, research projects, and data-driven businesses.

To create a custom query in DBpedia, you can use the SPARQL query language.

`PREFIX dbo: <http://dbpedia.org/ontology/>`
`PREFIX dbr: <http://dbpedia.org/resource/>`

`SELECT ?language ?developer ?influencedBy`
`WHERE {`
  `?language a dbo:ProgrammingLanguage ;`
            `dbo:developer ?developer ;`
            `dbo:influencedBy dbr:C_(programming_language) ;`
            `rdfs:label ?language .`
`}`
`ORDER BY ?language`

This query uses two prefixes: dbo for the DBpedia ontology and dbr for DBpedia resources. It selects three variables: ?language, ?developer, and ?influencedBy. It retrieves all programming languages that were developed by a certain entity and were influenced by the C programming language, along with their developers and labels.

You can execute this query in the DBpedia SPARQL endpoint at http://dbpedia.org/sparql. Once you've entered the query, click the "Run Query" button to see the results.