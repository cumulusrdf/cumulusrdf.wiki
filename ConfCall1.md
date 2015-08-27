  * Software: Skype
  * Date: 10th April 2014
  * Agenda:
    * What are key features that are currently missing?
    * What are the intended uses-cases for your deployment of CumulusRDF?
    * How to increase the number of users?
  * Participants: Andreas Harth, Sebastian, Andrea, Federico, Andreas Wagner
  * Next Steps:
    * Contribute to the page [mid/long-term goals page](RoadMap_Ideas.md)
    * Discuss outcome of contributions to this page in the next call (in 1-2 weeks), Andreas Wagner will organize the call
  * Summary:
    * **What are key features that are currently missing?**
      * Distributed Query processing (Andreas Wagner)
        * See: A Distributed Graph Engine for Web Scale RDF Data
        * See: Scaling Queries over Big RDF Graphs with Semantic Hash Partitioning
        * Exploit internal features of Casssanda //Andreas Harth
      * Supporting Processing and Buffering of RDF Streams (Andreas Wagner)
        * See: http://storm.incubator.apache.org/ + https://github.com/hmsonline/storm-cassandra
        * RDF Streams: http://www.w3.org/community/rsp/
          * Data model: http://www.w3.org/community/rsp/wiki/RDF_Stream_Models
          * Implementations: http://www.w3.org/community/rsp/wiki/RDF_Stream_Processors_Implementation
      * In general, support "distributed processing" (Federico)
      * Support of keyword search queries (Andrea)
        * See issue 35 (on Google Code)
      * Look at Linked Data Platform project from W3C (http://www.w3.org/2012/ldp/wiki/Main_Page) (Andreas Harth)
        * They provide nice ideas for a clean REST interface
    * **What are the intended uses-cases for your deployment of CumulusRDF?**
      * Short introduction to Federico's "Smart meter" deployment
      * Short introduction to Andrea's "bibliographic data management" deployment
      * Short introduction to Andreas's [iZEUS](http://izeus.kit.edu) deployment
    * **How to increase the number of users?**
      * Make features and benchmark's more visible (Andrea + Andreas)
      * Create a "nicer" webpage (Sebastian)
      * Abstract from a concrete storage technology (in our case: Cassandra) and allow CumulusRDF to be deployed over other NoSQL stores as well (Andrea)
        * See: https://github.com/impetus-opensource/Kundera