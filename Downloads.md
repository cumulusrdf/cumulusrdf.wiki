See also [out getting started page](GettingStarted.md) for instructions on how to use CumulusRDF.

# Latest Stable Release

See also our [changelog](Changelog.md) wiki page.

## v1.0.1
  * March 11th 2014: [CumulusRDF v1.0.1 CLI jar](https://cumulusrdf.googlecode.com/svn/wiki/downloads/cumulusrdf-1.0.1.jar)
  * March 11th 2014: [CumulusRDF v1.0.1 war](https://cumulusrdf.googlecode.com/svn/wiki/downloads/cumulusrdf-1.0.1.war)

## v1.0.0
  * Nov. 21th 2013: [CumulusRDF v1.0.0 CLI jar](https://code.google.com/p/cumulusrdf/downloads/detail?name=cumulusrdf-1.0.0-jar-with-dependencies.jar)
  * Nov. 21th 2013: [CumulusRDF v1.0.0 war](https://code.google.com/p/cumulusrdf/downloads/detail?name=cumulusrdf-1.0.0.war)

# Nightly Builds

Find information about the latest changes in the above nightly build in our [roadmap](Roadmap.md).

## v1.1.x

  * Milestone v1.1: http://dev.aifb.kit.edu/jenkins/job/CumulusRDF-Milestone-v1.1/modules
  * See also: [source changes](http://dev.aifb.kit.edu/jenkins/job/CumulusRDF-Milestone-v1.1/changes)

## v1.0.x

  * Milestone v1.0: http://dev.aifb.kit.edu/jenkins/job/CumulusRDF-Milestone-v1.0/edu.kit.aifb$cumulusrdf/
  * See also: [source changes](http://dev.aifb.kit.edu/jenkins/job/CumulusRDF-Milestone-v1.0/changes)

# Source

You can checkout the source using [SVN](http://code.google.com/p/cumulusrdf/source/checkout) or use Maven:

```
  <repositories>
    <repository>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
      <id>cumulusrdf-repo</id>
      <url>http://cumulusrdf.googlecode.com/svn/repository</url>
    </repository>
  </repositories>

  <dependencies>
    <dependency>
      <groupId>edu.kit.aifb</groupId>
      <artifactId>cumulusrdf</artifactId>
      <version>1.0.1</version>
      <scope>compile</scope>
    </dependency>
  </dependencies>
```
