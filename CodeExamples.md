CumulusRDF implements a Sesame Sail that can be used to access the RDF store. All the important features of a Sail are implemented, but transactions are not supported until now.

### Connecting to the store with Java/Sesame

```Java
boolean tripleStore = ...;

Sail sail = new CumulusRDFSail(tripleStore ? new TripleStore() : new QuadStore());
sail.initialize()

SailRepository repo = new SailRepository(sail);
RepositoryConnection connection = null;
try {
    repo.getConnection();
    // Do something with the connection... (see below)
} finally {
    if (connection != null) {
        try { connection.close(); } catch (final RepositoryException ignore) { }
    }   
}
```

You can now do anything with CumulusRDF that you can do with any other Sesame Sail repository.

### Insert and Delete with Sesame

```Java
connection.add(new File("/path/to/data.nt"), null, RDFFormat.NTRIPLES);
...
connection.remove(
     new URIImpl("http://youruri.com/subject"), 
     new URIImpl("http://youruri.com/predicate"), 
     new URIImpl("http://youruri.com/object"));
```

### Querying (SPARQL) with Sesame

```Java
Query query = connection.prepareQuery(QueryLanguage.SPARQL, "Your query");

// ASK Query
if (query instanceof BooleanQuery) {
    boolean result = ((BooleanQuery) query).evaluate();
    System.out.println(result);
}

// SELECT Query
if (query instanceof TupleQuery) {
    TupleQueryResult result = ((TupleQuery) query).evaluate();

    while (result.hasNext()) {
        // The result is an iterator of BindingSet, a binding is a name/value
        // pair, the names correspond to the variables used in the query.
        System.out.println(result.next().getBinding("YourVariable"));
    }

    // Do not forget!
    result.close();
}

// CONSTRUCT Query
if (query instanceof GraphQuery) {
    GraphQueryResult result = ((GraphQuery) query).evaluate();

    while (result.hasNext()) {
        // The result is an iterator of Statement, which is a RDF triple or quad.
        System.out.println(result.next());
    }

    // Do not forget!
    result.close();
}
```

For more information see the Sesame documentation.

## Using the store directly with Java

You can also use the CumulusRDF store directly. Specifically, for bulk loading, this is the preferred way as it leverages the internal CumulusRDF bulk loader (not exposed in Sesame public API)

```Java

boolean tripleStore = ...
final Store store = tripleStore ? new TripleStore() : new QuadStore();
store.open();
```

You can now add or remove data from the store as following:

```Java
// Adding a n-triples file
store.bulkLoad("/path/to/file", RDFFormat.NTRIPLES);

// Adding a set of triples or quads
// If you use a triple store, all arrays must have a length of 3,
// if you are using a quadstore, the length has to be 4.
Iterable<Statement> yourNodes = ...;
store.addData(yourNodes.iterator());

// Removing a set of triples or quads
// If you use a triple store, all arrays must have a length of 3,
// if you are using a quadstore, the length has to be 4.
Iterable<Statement> yourNodes = ...;
store.removeData(yourNodes.iterator());
```

Querying can also be done on this level, but it is much more basic than a SPARQL query. You pass a triple or quad pattern. That is a normal triple or quad, but it can have variables instead of values. A variable is represented by a `null` value.

```Java
// Requesting all quads with a given predicate and object.
Iterator<Value []> result = store.query(new Value[] {
        null,
        new Resource("http://example.com/predicate"),
        new Resource("http://example.com/object"),
        null}, 1000);
```

The same can be done for a triple store, just use an array with 3 elements. The elements in the array represent the subject, predicate, object and context in that order.
The last parameter is the limit, it describes the maximum amount of triples or quads that should be returned.