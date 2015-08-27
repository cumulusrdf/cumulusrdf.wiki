Currently we have an abstract and technology unaware supertype layer: Store and we have one implementation of it CassandraRdfStore (really we have two, triple and quad store). What I tried to explain yesterday with my wonderful english is

- make this implementation (that is, the cassandra impl) pluggable
- create other pluggable implementations that use different tenchologies

So, on top of that, the result will be a set of pluggable maven modules like

- cumulusrdf-cassandra
- cumulusrdf-hbase
- cumulusrdf-solr
...

The first will contain all concrete classes that are now in cumulusrdf-core and are related to Cassandra
The second will contain something like HBaseRdfStore, HBaseTripleStore, HBaseQuadStore
The third will contain SolrTripleStore, SolrQuadStore
... and so on

So from code or configuration you will be able to do something like that (AbstractFactory)

final Store store = StoreFactory.createStore(StoreFactory.CASSANDRA)

or

Store store = StoreFactory.createStore(StoreFactory.DEFAULT) // it defaults to Cassandra but without explicitly declaring it :)

In this way you could use one implementation or another just changing that line (or configuration).
(Or, but now I'm dreaming, you can use a cluster of CumulusRDF nodes with eterogeneous technologies :) some of them are using HBase, some of them Cassandra)

Storm, and other stuff we discussed yesterday will use the public interface of CumulusRDF, that is, the Store class (and other high level interfaces) so it should be unaware about the concrete technology CumulusRDF is using.


1.) make the insert/query/delete methods in edu.kit.aifb.cumulus.store.**generic, i.e., only keep the logical index structure as described in [1](1.md)
2.) make the DOA s in edu.kit.aifb.cumulus.util.hector generic
3.) create modules as you described below and start with "cumulusrdf-cassandra" by simply moving all these cassandra-specific implementations in this module**

The things to consider:
**counter implementation in edu.kit.aifb.cumulus.util.hector is specific to cassandra - we probably need to think about our own implementation (independent of Cassandra counters)** we need to check config, which will feature storage-specific options, and only allow matching stores to be created