# Code Examples

## Using CumulusRDF as [Sesame](http://www.openrdf.org/) Sail

CumulusRDF implements a Sesame Sail that can be used to access the RDF store. All the important features of a Sail are implemented, but transactions are not supported until now.

### Connecting to the store with Java/Sesame

```

import edu.kit.aifb.cumulus.store.Store;
import edu.kit.aifb.cumulus.store.CassandraRdfHectorQuads;
import edu.kit.aifb.cumulus.store.CassandraRdfHectorTriple;
import edu.kit.aifb.cumulus.store.sesame.CumulusRDFSail;
import org.openrdf.sail.Sail;
import org.openrdf.repository.sail.SailRepository;
import org.openrdf.repository.RepositoryConnection;

Store crdf;

// If you are using a quadstore
crdf = new CassandraRdfHectorQuads("host1:9160,host2:9160", "YourKeyspace");
// If you are using a triplestore
crdf = new CassandraRdfHectorTriple("host1:9160,host2:9160", "YourKeyspace");

Sail sail = new CumulusRDFSail(crdf);
sail.initialize();

SailRepository repo = new SailRepository(sail);
RepositoryConnection connection = repo.getConnection();
```

You can now do anything with CumulusRDF that you can do with any other Sesame Sail repository.

### Insert and Delete with Sesame

```

import org.openrdf.repository.RepositoryConnection;
import org.openrdf.model.impl.URIImpl;
import org.openrdf.rio.RDFFormat;
import java.io.File;

// Use the "Connecting to the store with Java" example to get a
// RepositoryConnection object.
RepositoryConnection connection = ...;

// Adding quads (For triples, just use the corresponding file type)
connection.add(new File("Your .nq file"), null, RDFFormat.NQUADS);

// Removing quads
connection.remove(new URIImpl("http://youruri.com/subject"), new URIImpl("http://youruri.com/predicate"), new URIImpl("http://youruri.com/object"), new URIImpl("http://youruri.com/context"));
```

### Querying (SPARQL) with Sesame

```

import org.openrdf.repository.RepositoryConnection;
import org.openrdf.query.Query;
import org.openrdf.query.QueryLanguage;
// ASK query
import org.openrdf.query.BooleanQuery;
// SELECT query
import org.openrdf.query.TupleQuery;
import org.openrdf.query.TupleQueryResult;
// CONSTRUCT query
import org.openrdf.query.GraphQuery;
import org.openrdf.query.GraphQueryResult;

// Use the "Connecting to the store with Java" example to get a
// RepositoryConnection object.
RepositoryConnection connection = ...;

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

You can also use the CumulusRDF store directly. To do this, you need to create a `Store` object as following:

```
import edu.kit.aifb.cumulus.store.AbstractCassandraRdfHector;
import edu.kit.aifb.cumulus.store.CassandraRdfHectorQuads;
import edu.kit.aifb.cumulus.store.CassandraRdfHectorTriple;

AbstractCassandraRdfHector crdf;

// If you are using a quadstore
crdf = new CassandraRdfHectorQuads("host1:9160,host2:9160", "YourKeyspace");
// If you are using a triplestore
crdf = new CassandraRdfHectorTriple("host1:9160,host2:9160", "YourKeyspace");

crdf.open();
```

You can now add or remove data from the store as following:

```
import org.semanticweb.yars.nx.Node;

// Adding a nquads file
crdf.bulkLoad("/path/to/file", RDFSerializationFormats.NQ);

// Adding a set of triples or quads
// If you use a triple store, all arrays must have a length of 3,
// if you are using a quadstore, the length has to be 4.
Iterable<Node[]> yourNodes = ...;
crdf.addData(yourNodes.iterator());

// Removing a set of triples or quads
// If you use a triple store, all arrays must have a length of 3,
// if you are using a quadstore, the length has to be 4.
Iterable<Node[]> yourNodes = ...;
crdf.removeData(yourNodes.iterator());
```

Querying can also be done on this level, but it is much more basic than a SPARQL query. You pass a triple or quad pattern. That is a normal triple or quad, but it can have variables instead of values. A variable is represented by a `null` value.

```
// Requesting all quads with a given predicate and object.
Iterator<Node[]> result = crdf.query(new Node[] {null,
        new Resource("http://example.com/predicate"),
        new Resource("http://example.com/object"), null}, 1000);
```

The same can be done for a triple store, just use an array with 3 elements. The elements in the array represent the subject, predicate, object and context in that order.
The last parameter is the limit, it describes the maximum amount of triples or quads that should be returned.