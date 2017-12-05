### Queries
Spanqit supports all of the query types described by the [SPARQL 1.1 Query Spec](https://www.w3.org/TR/2013/REC-sparql11-query-20130321/) as well as the [SPARQL 1.1 Update Spec](https://www.w3.org/TR/sparql11-update/). The `Queries` class provides static methods to instantiate the various query objects. For example:
```java
SelectQuery select = Queries.SELECT();
ConstructQuery construct = Queries.CONSTRUCT();
```
Query objects provide methods to set or add the various elements appropriate for the type of query:
```java
Prefix ex;
Variable product;
TriplePattern personWroteBook, personAuthoredBook;

// ...

select.prefix(ex).select(product).where(product.isA(ex.iri("book"));
construct.prefix(ex).construct(personWroteBook).where(personAuthoredBook);
```
[Creating Elements >](Elements)