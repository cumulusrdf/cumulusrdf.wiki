Note, a roadmap depicting our future development may be found [here](Roadmap.md).

# V1.0.1

Started work on:
  * issue 19 (on Google Code)
  * issue 20 (on Google Code)

Fixed issues:
  * issue 13 (on Google Code)
  * issue 3 (on Google Code)
  * issue 16 (on Google Code)
  * issue 23 (on Google Code)
  * issue 24 (on Google Code)
  * issue 28 (on Google Code)
  * issue 30 (on Google Code)

# V1.0.0

  * Support Cassandra v1.2.6
  * Use of Hector v1.1-4 + Sesame v2.7.8
  * Major code cleanup and refactoring
  * Added simple selectivity estimation based on heuristics => improved SPARQL performance
  * Added support for quad storage
  * Added dictionary encoding for triples/quads in order to allow a more efficient storage and retrieval of data
  * Added support for SPARQL1.1
  * Switch to Maven for dependency management
  * Added additional (optional) triple indexes for more efficient range queries

# V0.6.0
  * SPARQL support and implementation of SesameSail

# V0.5.2
  * new version of Cassandra (1.1.0) and Hector (1.0.6-SNAPSHOT)
  * few small cleanups in the code