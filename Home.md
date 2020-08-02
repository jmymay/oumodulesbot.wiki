# Welcome to the oumodulesbot wiki!

## Example SPARQL queries for new features

### Courses for given Qualification
<table><tbody>
<tr><th>SPARQL</th><th>Example results<br/>(screenshot from <a href="https://data.open.ac.uk/query">https://data.open.ac.uk/query</a>)</th></tr>
<tr><td></td><td></td>  <!-- "fixes" the row bacgkround being the same as code block background -->
<tr><td>

```sparql
PREFIX aiiso: <http://purl.org/vocab/aiiso/schema#>
PREFIX ou: <http://data.open.ac.uk/saou/ontology#>
PREFIX xcri: <http://xcri.org/profiles/catalog/1.2/>
PREFIX rdf: <http://www.w3.org/2000/01/rdf-schema#>

SELECT
    (CONCAT(?pathwayCode, " (", STRBEFORE(?pathwayLabel, " * "), ")") AS ?pathway)
	(STRAFTER(STRAFTER(?stageLabel, ?pathwayLabel), " - Stage ") AS ?stage)
    ?courseCode
WHERE {
    ?qual aiiso:code "Q31" ;  # shouldn't be hardcoded, but it's just an example
          ou:hasPathway ?pw .
  	
    ?pw aiiso:code ?pathwayCode ;
        rdf:label ?pathwayLabel ;
        ou:hasStage ?stg .
 
    ?stg ou:includesCompulsoryCourse ?course ;
         rdf:label ?stageLabel .
    
    { ?course xcri:internalID ?courseCode }  UNION { ?course aiiso:code ?courseCode }
}
LIMIT 20
```

</td>
<td>

![Example results table](https://github.com/jkozera/oumodulesbot/blob/wiki-pics/example-sparql-courses-for-qualification.png)

</td></tr></tbody></table>


