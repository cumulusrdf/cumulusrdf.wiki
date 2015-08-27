# Milestones

## v2.x.x

  * Better selectivity estimation, i.e., collect meaningful statistics for, e.g., triple pattern, join pattern, issue 14 (on Google Code).
  * Support for transaction in Sesame, see issue 15 (on Google Code).
  * ...


## v1.2.0
  * issue 17 (on Google Code) **//ttl support**
  * issue 57 (on Google Code) **//modular storage**
  * issue 58 (on Google Code) **//JMX support**
  * issue 52 (on Google Code) //benchmark module
  * issue 63 (on Google Code) //VM image for easy test deployment
  * issue 47 (on Google Code) //Cirrus - CLI
  * issue 66 (on Google Code) //backend module for HBase
  * issue 79 (on Google Code) //LDP

## v1.1.0

  * **ETA: Mid May**
  * Next [telco](ConfCalls.md) shortly before the release

  * Support Cassandra 2.x., see issue 12 (on Google Code). _//done_
  * issue 18 (on Google Code) _//done_
  * issue 17 (on Google Code) _//good enough for 1.1.0_
  * issue 20 (on Google Code) **//open TODO**
  * issue 19 (on Google Code)
  * issue 36 (on Google Code) _//won't fix_
  * issue 21 (on Google Code) _//almost done_
  * issue 50 (on Google Code) _//minor_
  * issue 51 (on Google Code) _//minor_
  * issue 61 (on Google Code) _//minor_
  * issue 59 (on Google Code) _//minor_ (**switch to Apache License**)
  * issue 62 (on Google Code) _//minor_ (documentation issue)
  * issue 64 (on Google Code) _//done_
  * issue 69 (on Google Code) //configuration, important
  * issue 70 (on Google Code) _//minor_

## v1.0.2

  * issue 70 (on Google Code) _//minor_
  * issue 59 (on Google Code) _//minor_ (**switch to Apache License**)

## v1.0.1
  * Remove dependencies to NxParser and Yars, only use Sesame model/parsers/writers, see issue 13 (on Google Code).
  * issue 3 (on Google Code)
  * issue 16 (on Google Code)
  * issue 23 (on Google Code)
  * issue 24 (on Google Code)
  * issue 28 (on Google Code)
  * issue 30 (on Google Code)

# Performance Issues

## Benchmark Results

### v0.6.0
  * Results: http://ribs.csres.utexas.edu/nosqlrdf/
  * Paper: [NoSQL Databases for RDF: An Empirical Evaluation](http://ribs.csres.utexas.edu/nosqlrdf/nosqlrdf_iswc2013.pdf)

### v1.0.0
  * TODO

## Read Performance

### SPARQL Performance
  * Better selectivity estimation, i.e., collect meaningful statistics for, e.g., triple pattern, join pattern, issue 14 (on Google Code).
  * Use sort-merge join instead of current nested-loop join, issue 26 (on Google Code).
  * Evaluate entity queries via a single scan, instead of multiple joins, issue 27 (on Google Code).
  * Use multiget feature of cassandra, issue TODO
  * Use CQL prepared statements, issue TODO
  * Use cassandra data partitioning based on query loads/characteristics, issue TODO

### Single triple pattern lookup

## Write Performance

  * Dictionary Performance, issue 19 (on Google Code).
  * Use CQL prepared statement for RDF insert implementation, issue TODO
  * ...

# Other Features and Issues

  * Simple keyword search (just a conjunction of terms tokenised from literals, as e.g. done in 4store), issue 35 (on Google Code)
  * issue 21 (on Google Code)