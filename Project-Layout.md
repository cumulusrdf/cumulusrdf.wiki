The project uses a multi-module Apache Maven layout detailed below:

* cumulusrdf 
 * cumulusrdf-framework
 * cumulusrdf-core
 * cumulusrdf-pluggable-storage
   * cumulusrdf-pluggable-storage-cassandra12x-hector-full-tp-index     
    * cumulusrdf-pluggable-storage-cassandra2x-cql-full-tp-index
 * cumulusrdf-standalone
 * cumulusrdf-web-module
 * cumulusrdf-test-framework   
 * cumulusrdf-integration-tests
     
### cumulusrdf
This is the top level module which acts as parent container and hosts some sample configuration and development files (e.g. checkstyle, eclipse-code-formatter)

### cumulusrdf-framework
The module contains all classes that are supposed to be considered as "extension points". 

### cumulusrdf-core
Core classes and current CumulusRDF implememtation of the framework module above.

### cumulusrdf-pluggable-storage
The pluggable storage module has been introduced with version 1.1. That allows to maintain several pluggable storage modules, allowing CumulusRDF to use different backends. At the moment there are two supported storage: Apache Cassandra 1.2.x and 2.x. The project is a container (i.e. pom packaging) of all available storage modules.

### cumulusrdf-pluggable-storage-cassandra12x-hector-full-tp-index
Pluggable storage module for Apache Cassandra 1.2.x (using Hector as client API).
     
### cumulusrdf-pluggable-storage-cassandra2x-cql-full-tp-index
Pluggable storage module for Apache Cassandra 2.x (using Datastax driver as client API).

### cumulusrdf-standalone
Also known as **Cirrus**, the standalone module offers a Command Line Interface for dealing with CumulusRDF.

### cumulusrdf-web-module
Also known as **Cirrus**, the standalone module offers a Command Line Interface for dealing with CumulusRDF.

### cumulusrdf-test-framework
The module contains several things used in unit and integration tests. 

### cumulusrdf-integration-tests
As the name suggests, the module contains the integration test Suite.