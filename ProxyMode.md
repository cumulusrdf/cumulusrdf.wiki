# Introduction

In proxy mode CumulusRDF acts as a proxy server for other Linked Data applications and allows you to easily deploy arbitrary datasets as Linked Data for local testing and research.

# Configuration

See [ConfigParameters](ConfigParameters.md) wiki page.

# Loading

Loading quads (.nq files) will provide the necessary index structures for proxy mode.

```
java -cp cumulusRDF.jar edu.kit.aifb.cumulus.cli.Main Load -i data.nq
```

See also [CLI](CLI.md) wiki page.

Example data is given in the SVN: [data.nq](http://code.google.com/p/cumulusrdf/source/browse/trunk/src/test/resources/quads.nq).

# Usage

In proxy mode, CumulusRDF can be used as a proxy server for other Linked Data applications. Any proxy HTTP request made to CumulusRDF will be served as a Linked Data request, i.e. CumulusRDF will return a description of the requested URL.

For example, you can use `curl` to retrieve a description of `dbpedia:Karlsruhe` (assuming you actually have DBpedia data deployed in your CumulusRDF instance):

```
curl -x http://localhost:8080 -H "Accept: application/rdf+xml" http://dbpedia.org/resource/Karlsruhe
```