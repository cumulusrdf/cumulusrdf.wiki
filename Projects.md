## AIFB, KIT

At the institute <a href="http://www.aifb.kit.eud" target="_new">AIFB</a> at the Karlsruhe Institute of Technology (KIT), we currently use CumulusRDF in the <a href="http://www.izeus.kit.edu" target="_new">iZEUS</a> and <a href="http://xlime.eu" target="_new">xLime</a> project.

### iZEUS

In the iZEUS project, we store real-time RDF data streams from a fleet of electric vehicles in CumulusRDF. Further information can be found:
  * on the <a href="http://www.izeus.kit.edu" target="_new">iZEUS</a> project website.
  * on the <a href="http://planetcassandra.org/blog/post/open-source-rdf-datastore-cumulusrdf-used-for-real-time-vehicle-data-monitoring-powered-by-apache-cassandra" target="_new">Planet Cassandra</a> blog.

### xLime

On the other hand, in the xLime project, we store RDF data streams from a wide range of use-case partners. The stored data streams are exploited by a CEP engine as historic data.

## @Cult

<a href="http://www.atcult.it" target="_new">@Cult</a> is a small company, which works in libraries and bibliographic domain. As consequence of that, main products are Library Management Systems and Online Public Access Catalogues an example being Bibliographic catalogue Trentino.

The company is located in Rome and has a lot of customers: the most important are the Pontifical libraries network in Rome and the Trentino library network (about 700 interconnected libraries).

### Bibliographic Data Management

The project where we are using Cassandra is a conversion pipeline, which gets bibliographic data in input and outputs RDF triples.

The total number of records to process is quite big. In addition, while the input data (the bibliographic format) is binary and concise, the RDF output is, due to its nature, very huge. That’s one of the most important aspects that led our choice about the storage.

Output data is stored in Cassandra by means of CumulusRDF, an RDF store, which also provides a SPARQL endpoint, so once the data is in, users can begin to query it.

See also our <a href="http://planetcassandra.org/blog/post/cult-turns-the-page-to-apache-cassandra-translating-over-700-libraries-into-the-digital-age" target="_new">PlanetCassandra</a> blog post.