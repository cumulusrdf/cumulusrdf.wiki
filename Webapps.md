# CRUD Servlet

The CRUD servlet lets you do the CRUD operations with HTTP. To use the CRUD servlet, send requests to

```
http://localhost:8080/cumulus/crud
```

**Parameters are expected to be given in [NTriples syntax](http://www.w3.org/TR/n-triples/), e.g., <http://example.org/id/s1> for resource http://example.org/id/s1.**

## Inserting: POST

To insert triples, send a **HTTP POST** request.
The content-type header has to be set to either **text/plain** for NTriples data or **application/rdf+xml** for **RDF-XML** data.
The POST body must contain the data in the specified form.

Example:

```
HTTP POST
http://localhost:8080/cumulus/crud

DATA:
"<http://example.org/id/s1> <http://example.org/id/p1> <http://example.org/id/o1> . \n
<http://example.org/id/s1> <http://example.org/id/p1> <http://example.org/id/o2> ."
```

## Updating: PUT

To update a triple, send a **HTTP PUT** request.
The parameters can be specified as URL parameters or in the request body like this:

```
s=<http://example.org/id/s1>
p=<http://example.org/id/p1>
```

The parameters are:
  * **s, p, o, c**: for the subject, predicate and object of the old triple. If not all values are given, that parameter is treated as variable (and the first triple that is bound is updated).
  * **s2, p2, o2, c2**: for the subject, predicate and object that should act as replacement for the old triple. If some of this parameters is not given, the respective part of the triple remains unchanged. For example, if no subject is given, only the predicate and object are updated.

**The context parameters c and c2 are only used if the storage layout is set to "quad", see [ConfigParameters](ConfigParameters.md) wiki page**

## Deleting: DELETE

To delete a triple, send a **HTTP DELETE** request.

The request takes the following parameters:
  * **s, p, o, c**: for the subject, predicate and object of the triple to delete. One or two of the parameters can be left out, which deletes all triples with the given parameters. For example, if no subject is given, all triples with the given predicate and object are deleted.
  * **URL**: a specific resource. If this is given, all triples having this resource as subject or object are deleted.

**The context parameter c is only used if the storage layout is set to "quad", see [ConfigParameters](ConfigParameters.md) wiki page**


Example:

```
HTTP DELETE
http://localhost:8080/cumulus/crud?url=<http://example.org/id/s1>
```

## Querying: GET

To request triples, send a **HTTP GET** request.
This method returns triples that have the given URL as subject or object.

The parameters are:
  * **URL**: for the URL that should be subject or object of the returned triples.

# SPARQL Servlet

The SPARQL servlet can be reached at

```
http://localhost:8080/cumulus/sparql
```

and it supports [SPARQL1.1](http://www.w3.org/TR/sparql11-overview/).
The servlet has the following parameters:

  * **query**: A SPARQL query to execute.
  * **update**: A SPARQL UPDATE query to execute. Is only executed if the query parameter is not set.
  * **base-uri**: The base-uri used to resolve relative uris.

The result will be formatted according to the **accept-header**.

For nice SPARQL GUIs that have been used/tested with CumulusRDF, see our [UI](UserInterface.md) page.