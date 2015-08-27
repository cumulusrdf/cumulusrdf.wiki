# Try CumulusRDF

If you just want to try CumulusRDF - **without setting up a Cassandra server and/or servlet container** - you can run CumulusRDF with an embedded Cassandra and Tomcat server. Note, for this, you need to have [Maven](http://maven.apache.org/) installed at your system.

  * First check the latest code from our trunk in the [SVN](http://code.google.com/p/cumulusrdf/source/checkout).
  * Go to the root of CumulusRDF and run (e.g., via command line)
```
mvn clean cassandra:stop cassandra:start tomcat7:run 
```
  * CumulusRDF is running at
```
http://localhost:9090/cumulus 
```

# Requirements for a Production/Development Environment

Since CumulusRDF uses [Apache Cassandra](http://cassandra.apache.org/) as storage backend, you will need a running Cassandra cluster on your machine(s) in order to use CumulusRDF.

For details on how to deploy Cassandra, please see:
  * http://cassandra.apache.org/
  * http://www.datastax.com/

**Important: CumulusRDF does currently not work with Cassandra 2.x (this support will soon be added - see [roadmap](Roadmap.md) page). CumulusRDF has been tested with Cassandra 1.2.x and 1.1.x. The recommended version is: Cassandra 1.2.x.**

# Deployment

CumulusRDF can be deployed to any servlet container. Download the current .war from the [download page](Downloads.md).
Note, CumulusRDF has been tested with [Tomcat6 and Tomcat7](http://tomcat.apache.org).

You should then configure the webapp as described on the [ConfigParameters](ConfigParameters.md) page.

After doing that, you can use the [Webapps](Webapps.md) included in CumulusRDF.

Further, you may also use [user interfaces](UserInterface.md) to browse/query/modify your store.

# Development

You can checkout the source using [SVN](http://code.google.com/p/cumulusrdf/source/checkout) or use maven for dependency management:

```
  <repositories>
    <repository>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
      <id>cumulusrdf-repo</id>
      <url>http://cumulusrdf.googlecode.com/svn/repository</url>
    </repository>
  </repositories>

  <dependencies>
    <dependency>
      <groupId>edu.kit.aifb</groupId>
      <artifactId>cumulusrdf</artifactId>
      <version>1.0.1</version>
      <scope>compile</scope>
    </dependency>
  </dependencies>
```

See the [code examples](http://code.google.com/p/cumulusrdf/wiki/CodeExamples) for how to use CumulusRDF with [Sesame](http://www.openrdf.org/) or directly operating on the store.

# Command Line Interface

There are a number of command line interfaces, see [CLI](CLI.md) page. For this, you will need to download the [cumulusRDF CLI jar](Downloads.md).

# Help

Please see the [support wiki page](Support.md), if you run into problems or have questions on how to use cumulusRDF.