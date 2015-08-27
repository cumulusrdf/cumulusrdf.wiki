# What features are missing?
  * Distributed Query processing (Andreas Wagner)
    * See paper: A Distributed Graph Engine for Web Scale RDF Data
    * See paper: Scaling Queries over Big RDF Graphs with Semantic Hash Partitioning
    * See paper: EAGRE: Towards scalable I/O efficient SPARQL query evaluation on the cloud
    * Exploit internal features of Casssanda //Andreas Harth
  * Supporting Processing and Buffering of RDF Streams (Andreas Wagner)
    * See: http://storm.incubator.apache.org/ + https://github.com/hmsonline/storm-cassandra
    * RDF Streams: http://www.w3.org/community/rsp/
      * Data model: http://www.w3.org/community/rsp/wiki/RDF_Stream_Models
      * Implementations: http://www.w3.org/community/rsp/wiki/RDF_Stream_Processors_Implementation
    * In general supporting of "distributed processing" (Federico)
  * Support of keyword search queries (Andrea)
    * See issue 35 (on Google Code)
  * Abstract from a concrete storage technology (in our case: Cassandra) and allow CumulusRDF to be deployed over other NoSQL stores as well as (Andrea)
    * See: https://github.com/impetus-opensource/Kundera
  * Look at Linked Data Platform project from W3C (http://www.w3.org/2012/ldp/wiki/Main_Page) (Andreas Harth)
    * They provide nice ideas for a clean REST interface