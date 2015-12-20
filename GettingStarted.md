# Try CumulusRDF

If you just want to try CumulusRDF - **without setting up a Cassandra server and/or servlet container** - you can run CumulusRDF with an embedded Cassandra and Tomcat server. Note, for this, you need to have [Maven](http://maven.apache.org/) installed at your system.

  * First open a shell, then clone the [master branch] (https://github.com/cumulusrdf/cumulusrdf.git).
```
> cd /tmp
> git clone https://github.com/cumulusrdf/cumulusrdf.git cumulusrdf
```
  * The run a build with one the available profiles:
     * **cassandra12x-hector-full-tp-index**: Cassandra 1.2.x
     * **cassandra2x-cql-full-tp-index**: Cassandra 2.x
```
> mvn -DskipTests clean install -Pcassandra2x-cql-full-tp-index

[INFO] Scanning for projects...
[INFO] --------------------------------------------
[INFO] Reactor Build Order:
[INFO] 
[INFO] CumulusRDF: Top Level Project
[INFO] CumulusRDF: Framework
[INFO] CumulusRDF: Test Framework
[INFO] CumulusRDF: Pluggable Storages
[INFO] CumulusRDF: Cassandra 1.2.x (using Hector)
[INFO] CumulusRDF: Cassandra 2.x (using CQL)
[INFO] CumulusRDF: Core module
[INFO] CumulusRDF: Web module
[INFO] CumulusRDF: Standalone c/s module
[INFO] CumulusRDF: Integration tests module
...
[INFO] -----------------------------------------
[INFO] BUILD SUCCESS
[INFO] -----------------------------------------
[INFO] Total time: 9.520s
[INFO] Finished at: Sun Dec 20 09:18:31 CET 2015
[INFO] Final Memory: 28M/202M
[INFO] -----------------------------------------
```
The -DskipTests is because a)some integration tests are failing b)the integration test suite takes a lot of time.   
At this point you can start CumulusRDF with the following steps:

```
> cd cumulusrdf-web-module
> mvn farsandra:start tomcat7:run -Pcassandra2x-cql-full-tp-index
```
When everything is started you can use CumulusRDF programmatically, by means of its Client API, or through the HTTP endpoint ([Admin console](http://localhost:9090/cumulus) or [SPARQL endpoint](http://127.0.0.1:9090/cumulus/sparql?query=)  

# Requirements for a Production/Development Environment

Since CumulusRDF uses [Apache Cassandra](http://cassandra.apache.org/) as storage backend, you will need a running Cassandra cluster on your machine(s) in order to use CumulusRDF.

For details on how to deploy Cassandra, please see:
  * http://cassandra.apache.org/
  * http://www.datastax.com/

# Deployment

CumulusRDF can be deployed to any servlet container. Download the current .war from the [download page](Downloads.md).
Note, CumulusRDF has been tested with [Tomcat6 and Tomcat7](http://tomcat.apache.org).

You should then configure the webapp as described on the [ConfigParameters](ConfigParameters.md) page.

After doing that, you can use the [Webapps](Webapps.md) included in CumulusRDF.

Further, you may also use [user interfaces](UserInterface.md) to browse/query/modify your store.

# Development

You can fork this repository and contribute with pull requests. Any contribution is warmly welcome.

See the [code examples](http://code.google.com/p/cumulusrdf/wiki/CodeExamples) for how to use CumulusRDF with [Sesame](http://www.openrdf.org/) or directly operating on the store.

# Help

Please see the [support wiki page](Support.md), if you run into problems or have questions on how to use cumulusRDF.