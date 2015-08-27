# Configuring CumulusRDF

If you **deploy CumulusRDF as webapp** (see [GettingStarted](GettingStarted.md) wiki page), you may configure it as follows:

## Config Files

There are two possibilities to edit the configuration of CumulusRDF.

1.) Editing the web.xml in the _WEB-INF_ folder of the deployed CumulusRDF webapp.

An example [web.xml](http://code.google.com/p/cumulusrdf/source/browse/trunk/src/main/webapp/WEB-INF/web.xml) is provided in the SVN.

2.) Editing the cumulus.yaml in the root of your _classes_ folder of your deployed CumulusRDF webapp.

An example [cumulus.yaml](http://code.google.com/p/cumulusrdf/source/browse/trunk/src/main/resources/cumulus.yaml) is provided in the SVN.

**Note, if cumulus.yaml exists, no parameters will be read from the web.xml file.**

## Config parameters

See [cumulus.yaml](http://code.google.com/p/cumulusrdf/source/browse/trunk/src/main/resources/cumulus.yaml):

```

--- 
########################################################
## 		CumulusRDF configuration	      ##
########################################################

# Values: triple, quad
storage-layout: "triple"

# Build additional index for range queries over time and
# numerical values, e.g., queries like: SELECT * WHERE { ?s ?p ?o FILTER(?o >= "10"^^xsd:double ) }.
# Values: true, false.
# Default value: false.
storage-index-ranges: "false"

# In proxy mode, CumulusRDF acts as proxy for an URI in its
# dataset (see ProxyMode in docs)
# Values: true, false.
# Default value: false.
proxy-mode: "true"

# A URL that is used as prefix for a 
# Linked Data request. For example, "http://example.org/id/"
# if resources are "http://example.org/id/1", "http://example.org/id/2" ...
rest-servlet-url: "http://example.org/id/"

########################################################
## 		Cassandra configuration		      ##
##						      ##
## Please see 					      ##
##  * http://www.datastax.com/docs		      ##
##  * http://cassandra.apache.org/		      ##
########################################################

# Cassandra nodes that CumulusRDF should connect to
# comma-seperated list of "<host>:<port>" entries
cassandra-hosts: "localhost:9160"

# Keyspace in Cassandra cluster.
# By using several keyspaces, multiple CumulusRDF instances
# can store data in the same Cassandra cluster.
# Default value: "KeyspaceCumulus".
cassandra-keyspace: "KeyspaceCumulus"

# Number of replicas across the cassandra cluster.
# Default value: 1.
cassandra-replication-factor: "1"

# Cassandra read consistency.
# Default value: ONE.
cassandra-read-consistency: "ONE"

# Cassandra write consistency.
# Default value: ONE.
cassandra-write-consistency: "ONE"

```