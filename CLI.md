# Requirements

1.) The CLI can be used using the cumulusRDF jar on the [download page](Downloads.md).

2.) A running Cassandra cluster. See also [GettingStarted](GettingStarted.md) page.

# Basic Syntax

The basic syntax is:

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main <utility> [options...]
```

# Utilities

There are several utilities that can be used.

## Dump

Dumps all data from the store to an output file.

Options:
  * -o: Name of the output file.
  * -f: RDF serialization format.
  * -n: Cassandra hosts as comma-separated list ('host1:port1,host2:port2,...') (default localhost:9160).
  * -k: Cassandra keyspace (default KeyspaceCumulus).

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main Dump [options...]
```

## Load

Loads triples or quads from a file and stores them into the CumulusRDF store.

Options;
  * -i: Name of file to read
  * -n: Cassandra hosts as comma-separated list ('host1:port1,host2:port2,...') (default localhost:9160).
  * -k: Cassandra keyspace (default KeyspaceCumulus).
  * -r: Replication factor  (default: 1).
  * -s: Storage layout to use (triple|quad).
  * -b: Batch size - number of triples (default: 100).
  * -f: RDF serialization format: 'N-Triples', 'RDF/XML', ....

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main Load [options...]
```

## Query

Executes a SPARQL query on the store.

Options:
  * -k: Cassandra keyspace (default KeyspaceCumulus).
  * -n: Cassandra hosts as comma-separated list ('host1:port1,host2:port2,...') (default localhost:9160).
  * -q: SPARQL query string.
  * -s: Storage layout to use (triple|quad).

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main Query [options...]
```

## Remove

Removes the result set of a SPARQL query.

Options:
  * -k: Cassandra keyspace (default KeyspaceCumulus).
  * -n: Cassandra hosts as comma-separated list ('host1:port1,host2:port2,...') (default localhost:9160). For the CQL implementation, don't give the port ('host1,host2,...').
  * -q: SPARQL query string. Note: query must be a graph query, i.e., return an RDF graph as result.
  * -s: Storage layout to use (triple|quad) (needs to match webapp configuration).

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main Remove [options...]
```

# RDF Serialization Formats

Load CLI and Dump CLI provide a '-f' switch for the RDF serialization format. All common RDF formats are supported.

  * N-Triples
  * N-Quads
  * RDF/XML
  * LD-JSON
  * ...