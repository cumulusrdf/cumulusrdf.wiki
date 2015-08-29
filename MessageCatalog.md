# CumulusRDF Message Catalog

Each message produced by CumulusRDF has the following format :

```
&lt;pre>&lt;DATE> &lt;PRIORITY> &lt;MESSAGE-ID> : &lt;MESSAGE>&lt;/pre>
```

Where :

  * _DATE_ is the date and time at which the message was added;
  * _PRIORITY_  is the priority level. Could be one of the following : DEBUG, WARN, INFO, ERROR, FATAL;
  * _MESSAGE-ID_ if : is the message identifier. Each message has a unique id. It has the following format &lt;pre>&lt;CRDF-XXXXX>&lt;/pre>;
  * _MESSAGE_ is the log message.

For example

```
2014-01-15 17:05:42,105 INFO  &lt;CRDF-00011> : CUMULUS-RDF open for e-business.
```

## Informational Messages (INFO and DEBUG levels)

| **ID** | **Message** | **Description** |
|:-------|:------------|:----------------|
| CRDF-00001 | Startup procedure for CumulusRDF has been initiated |
| CRDF-00002 | Found config-file parameter | A _config-file_ parameter has been found in deployment descriptor |
| CRDF-00003 | Loading CumulusRDF configuration from classpath resource | A given classpath resource will be used as configuration source. |
| CRDF-00004 | Adding / replacing configuration attribute | A configuration attribute has been found. |
| CRDF-00005 | Loading CumulusRDF configuration from deployment descriptor. | System will load configuration from deployment descriptor. |
| CRDF-00007 | Assigning default values to configuration attributes | System is checking each configured attribute in order to see if there's a valid value or if a default value should be assigned |
| CRDF-00009 | CumulusRDF repository has been successfully initialized | Repository initialisation has been completed. |
| CRDF-00010 | CumulusRDF open for e-business | System is ready. |
| CRDF-00012 | CumulusRDF repository shutdown starts... | CumulusRDF repository shutdown procedure has been initiated. |
| CRDF-00012 | CumulusRDF repository has been shutdown | CumulusRDF repository has been shutdown successfully. |
| CRDF-00016 | Shutdown procedure for CumulusRDF has been initiated... | CumulusRDF shutdown procedure started. |
| CRDF-00017 | CumulusRDF has been shutdown | CumulusRDF has been shutdown successfully |
| CRDF-00018 | Explicit CumulusRDF store shutdown starts... | Probably due to a wrong initialisation, store needs to be explicitly closed. |
| CRDF-00020 | CumulusRDF store has been explicitly shutdown | The underlying RDF store has been successfully closed. |
| CRDF-00037 | Bulk load service read %s bytes from file upload.|
| CRDF-00038 | Bulk load service read %s bytes in total.|
| CRDF-00040 | Parsing %s content as ntriples. |
| CRDF-00041 | Parsing %s content as RDF/XML.|
| CRDF-00042 | Parsing %s content as quads.|
| CRDF-00046 | Batch bulk load service has been invoked with batchLimit = %s | Bulk load service starts |
| CRDF-00047 | Store is running with a pool of %s bulk workers. | System is logging how many (bulk load) workers are in the pool |
| CRDF-00049 | Store already open and connected to %s | Printed out in case the open() method on the Store is called twice |
| CRDF-00050 | Replication factor in use: %s | Cassandra replication factor in use |
| CRDF-00051 |  Consistency level in use: READ = %s, WRITE = %s | Cassandra consistency levels in use |
| CRDF-00052 | Store open and connected to %s | Store informs about its connection state |
| CRDF-00053 | Store listeners registry: %s | System is logging out all registered event listeners |
| CRDF-00054 | (Estimated) triples / quads deletion size: %s | Stat message indicating an estimated number of deleted triples |
| CRDF-00063 | Creating new schema... |
| CRDF-00064 | %s type-triples has been processed for this new schema. | How many type-triples this schema processed |
| CRDF-00065 | %s classes has been found for this new schema. | How many classes this schema includes |
| CRDF-00066 | Sampling over instances of %s class. |
| CRDF-00067 | %s instance-triples has been processed for this new schema. | How many instance-triples this schema processed |
| CRDF-00068 | Completed sampling: iterated over %s triples. |
| CRDF-00069 | Schema: %s  | Schema is printed out (debug message) |

### Error and Warning messages

#### CRDF-00006
  * **Message**: Missing one or more required configuration attributes (list of attributes)
  * **Description**: At least one required configuration attribute is missing.
  * **Action**: Check your configuration. The log message also includes a brief list of mandatory attributes.

#### CRDF-00008
  * **Message**: Unknown storage layout has been specified (layout)
  * **Description**: System has found a null, invalid or unknown store layout declaration.
  * **Action**: Check your configuration. At the moment valid values for storage layout are "triple" and "quad".

#### CRDF-00011
  * **Message**: Unable to initialize CumulusRDF repository. See below for further details
  * **Description**: Repository failed initialisation. Further details are available in the the stacktrace that follows the message.
  * **Action**: The stacktrace should give a clear explanation of what happened.

#### CRDF-00013
  * **Message**: Unable to shutdown CumulusRDF repository
  * **Description**: Repository shutdown failed. Further details are available in the stacktrace that follows the message.
  * **Action**: The stacktrace should give a clear explanation of what happened.

#### CRDF-00015
  * **Message**: CumulusRDF has been started, however there were failures during startup initialization. As consequence of that, System is supposed to be unstable. Please check your configuration, log files and try to fix problems.
  * **Description**: As the message says, during the startup procedure something went wrong, so you should find some error before this message.
  * **Action**: Usually this message refers to a congfiguration error or to an unavailability of external subsystems (e.g. Cassandra) at system startup

#### CRDF-00013
  * **Message**: Unable to explicitly shutdown the CumulusRDF store
  * **Description**: An exception has been thrown while closing the internal CumulusRDF store. Store needs to be explicitly close (usually) as consequence of a wrong initialisation.
  * **Action**: The stacktrace should give a clear explanation of what happened. Note that even if this error appears the store could be closed.

#### CRDF-00021
  * **Message**: Classpath resource (resource) doesn't lead to a valid input stream.
  * **Description**: The classpath resource indicated in the deployment descriptor for loading the configuration is not valid.
  * **Action**: Make sure the resource (i.e the file) exists and is readable.

#### CRDF-00022
  * **Message**: Received a malformed URI (uri)
  * **Description**: System has received a value (a string) which doesn't represent a valid URI.
  * **Action**: This usually happens during the invocation of REST / CRUD services. Make sure your client is sending a correct URI representation (according with the documentation of the target service)

#### CRDF-00023
  * **Message**: Missing mandatory parameter "uri"
  * **Description**: A service has been invoked without (null or empty string) the "uri" parameter, which is mandatory.
  * **Action**: Make sure your client a) is sending parameter called "uri" b) is sending a valid value for that parameter.

#### CRDF-00024
  * **Message**: Invalid request. At least one required parameter is missing. Query string was (query string)
  * **Description**: A service has been invoked without one or more required parameters.
  * **Action**: Make sure your client is sending all required parameters. The log message also reports the whole query string where you can see all received parameters. Be carefully: name are case-sensitive.

#### CRDF-00025
  * **Message**: Invalid request. At least one required parameter is missing. Query string was (query string)
  * **Description**: A service has been invoked without one or more required parameters.
  * **Action**: Make sure your client is sending all required parameters. The log message also reports the whole query string where you can see all received parameters. Be carefully: name are case-sensitive.

#### CRDF-00024
  * **Message**: A system internal failure has been detected. See below for further details.
  * **Description**: A CumulusRDF internal failure has been thrown.
  * **Action**: As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause.

#### CRDF-00026
  * **Message**: Not-well specified system internal failure has been detected. See below for further details.
  * **Description**: A system internal failure has been thrown.
  * **Action**: As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause.

#### CRDF-00027
  * **Message**: System was unable to parse the body of incoming request. See below for further details.
  * **Description**: System is not able to parse a source as a valid RDF stream. This occurs for example invoking the POST service of CRUD Servlet with malformed input data.
  * **Action**: Make sure your client is sending all required data. As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause. If enabled, the web servlet access log should contain the invalid request details.

#### CRDF-00028
  * **Message**: A POST request cannot be considered valid because its body seems empty.
  * **Description**: POST service requires input data in request body. The system is not able to gather any data from that stream.
  * **Action**: Make sure your client is sending all required data. If enabled, the web servlet access log should contain the invalid request details.

#### CRDF-00029
  * **Message**: Unable to parse a given stream as a valid RDF. See below for further details.
  * **Description**: An RDF Parser was unable to correctly parse a given inputstream.
  * **Action**: This usually has to do with malformed input data. As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause.

#### CRDF-00030
  * **Message**: Detected an I/O failure while serving a resource. See below for further details.
  * **Description**: An I/O failure occurred in web module.
  * **Action**: This has usually something to do with dynamic resources streaming. As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause.

#### CRDF-00031
  * **Message**: Detected an servlet component failure while serving a resource. See below for further details.
  * **Description**: An I/O failure occurred in web module.
  * **Action**: This is a catch-all failure for not-well specified errors occurred at web components layer. As suggested in the error message, the details (i.e.) stacktrace that follows the message should contain the exception cause.

#### CRDF-00032
  * **Message**: Received an invalid (NaN) 'l' parameter : %s
  * **Description**: As described, an invalid, specifically Not A Number,  l(imit) parameter has been received on a HTTP service (e.g. SPARQL)
  * **Action**: Check your client and make sure that parameter is correctly sent.

#### CRDF-00034
  * **Message**: Unknown or unsupported mime-type for Accept header / param: %s
  * **Description**: a (HTTP) service received and invalid accept header or parameter value.
  * **Action**: Check your client and make sure that parameter is correctly sent. Specifically make use the value sent corresponds to a valid and supported format.

#### CRDF-00035
  * **Message**: Missing URI or Pattern. At least one of them must be specified.
  * **Description**: The message comes from pattern service which requires URI or pattern parameter in order to execute.
  * **Action**: Check your client and make sure that parameter is correctly sent.

#### CRDF-00036
  * **Message**: This service requires a multipart file upload request.
  * **Description**: The message comes from upload (HTTP) service which requires a multipart file upload request.
  * **Action**: Check your client and make sure that request is correctly sent.

#### CRDF-00039
  * **Message**: Unable to proceed...no extension file given.
  * **Description**: The upload service received a file without extension and therefore is not able to detect the appropriate mime-type.
  * **Action**: Check your client and make sure that file to be uploaded has a supported extension.

#### CRDF-00043
  * **Message**: Unknown or unsupported file extension: %s
  * **Description**: The upload service received a file with an unknown extension and therefore is not able to proceed.
  * **Action**: Check your client and make sure that file to be uploaded has a supported extension.

#### CRDF-00044
  * **Message**: Unable to proceed, file %s has no data.
  * **Description**: The upload service received a file with no data.
  * **Action**: Check your client and make sure that file to be uploaded is not empty.

#### CRDF-00045
  * **Message**: Unable to proceed, missing 'query' or 'update' parameter.
  * **Description**: SPARQL service requires a 'query' or 'update' parameter.
  * **Action**: Check your client and make sure that the request contains a query or an update parameter (with an appropriate value)

#### CRDF-00055
  * **Message**: System internal failure while deleting data. See below for further details.
  * **Description**: An error occurred on the triple store during a delete request.
  * **Action**: As suggested see the application log contains all details about the failure.

#### CRDF-00057
  * **Message**: System internal failure while adding data. See below for further details.
  * **Description**: An error occurred on the triple store during an insert request.
  * **Action**: As suggested see the application log contains all details about the failure.

#### CRDF-00059
  * **Message**: Detected a bad double value (%s).
  * **Description**: This error occurs in case range indexes has been enabled and the object of a given triple is not a valid number (NaN)
  * **Action**: The message reports the bad value, so you need to check your input data in order to find and correct it.

#### CRDF-00060
  * **Message**: Detected a bad literal value (%s).
  * **Description**: This error occurs in case range indexes has been enabled and the object of a given triple is not a valid date (NaN)
  * **Action**: The message reports the bad value, so you need to check your input data in order to find and correct it.

#### CRDF-00061
  * **Message**: Query evaluation failure (%s). See below for further details.
  * **Description**: A failure in query evaluation.
  * **Action**: As suggested see the application log contains all details about the failure.

#### CRDF-00062
  * **Message**: Query evaluation failure (query = %s, LBound = %s, HBound = %s). See below for further details.
  * **Description**: A failure in a range query evaluation.
  * **Action**: As suggested see the application log contains all details about the failure.












