CumulusRDF implements (**since version v1.1.0**) the Sesame HTTPProtocol, so you use a remote server just like your local Sesame repository via Sesame's [HTTPRepository](http://openrdf.callimachus.net/sesame/2.7/apidocs/org/openrdf/repository/http/HTTPRepository.html).

```

import org.openrdf.repository.RepositoryConnection;
import org.openrdf.repository.http.HTTPRepository;

//Use org.openrdf.repository.http. HTTPRepository to connect to the remote repository.
//The connecting string should be in the pattern as <ServerURL>+repositories+<RepositoryID>
//e.g. with the serverURL=http://localhost:8080/cumulusrdf-web-module/
//and the RepositoryID=example, you connect to the Repository example on the server http://localhost:8080/cumulusrdf-web-module/.
HTTPRepository repo = new HTTPRepository("http://localhost:8080/cumulusrdf-web-module/repositories/example");

```

You can now do anything with CumulusRDF that you can do with any other Sesame Sail repository. See examples [here](CodeExamples.md).

NOTE:

  1. Currently, no matter which "RepositoryID" you use in the connection string, **the HTTPRepository will only connect to the default repository**. See issue 53 (on Google Code).
  1. Currently, there are problems with clear operation with null context. See issue 49 (on Google Code) for details.