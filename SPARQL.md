## SPARQL例

### 正答率の低い小問Top10（算数）

```sparql
PREFIX na: <https://w3id.org/jp-naaa/>
PREFIX cs: <https://w3id.org/jp-cos/>
PREFIX schema: <http://schema.org/>
select ?name ?description ?rate ?s where { 
?s a na:Item;
 cs:subjectArea cs:Elementary\/2017\/算数;
 na:correctAnswerRate ?rate;
 schema:name ?name;
 schema:description ?description 
}
ORDER BY ?rate
LIMIT 10
```
