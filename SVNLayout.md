Our cumulusRDF SVN is available at

<pre>https://cumulusrdf.googlecode.com/svn/</pre>

# Branches

Current development is done in the branches folder:

<pre>/branches</pre>

For instance, development for version 1.0.1 would be located in branch:

<pre>/branch/1.0.1</pre>

# Trunk

Latest stable version of cumulusRDF is located in our trunk

<pre>/trunk</pre>

Note, for each major milestone (and before further development) the code is "tagged" and a snapshot is created under:

<pre>/tags</pre>

## Trunk Layout

The trunk layout adheres to the standard Maven layout. See:

  * http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html
  * http://fusesource.com/docs/esb/4.2/deploy_osgi/Build-MavenDir.html

Most notably, we use:

  * <pre>/trunk/src/main/java</pre> for **production source** code
  * <pre>/trunk/src/main/resources</pre> for **production resources**
  * <pre>/trunk/src/test/java</pre> for **test source** code
  * <pre>/trunk/src/test/resources</pre> for **test resources**

# Maven Repository

Compiled cumulusRDF versions are distributed via Maven. For this, we have a maven repository under:

<pre>/repository</pre>

For instance, cumulusRDF version x.x.x is located at:

<pre>/repository/edu/kit/aifb/cumulusRDF/x.x.x</pre>

## Creation

Creating an entry in the mvn repository requires some hand work.
  1. You have to edit the `maven-metadata.xml`. Add the `<version>` tag and change the `<release>` tag if necessary. **Do not forget** to edit the `<lastUpdated>` tag. Its value should be the current date in this form: `yyyymmddhhmmss`.
  1. You have to regenerate the `maven-metadata.xml.md5` and `maven-metadata.xml.sha1` files with `md5sum` and `sha1sum`. (Just pipe the output like this: `md5sum file > file.md5`)
  1. Create a new folder with the version as name.
  1. Add the jar in that directory.
  1. Create the `.md5` and `.sha1` files for the jar.
  1. Add the `pom.xml`. Name it like the jar, but replace the file extension with `.pom`.
  1. Add the following part to the `.pom`:
```
<project [...]>
    <scm>
        <connection>svn:https://cumulusrdf.googlecode.com/svn/trunk</connection>
        <developerConnection>svn:https://cumulusrdf.googlecode.com/svn/trunk</developerConnection>
    </scm>

    [...]
</project>
```
  1. Create the `.md5` and `.sha1` files for the `.pom`.

# Javadoc

Javadoc is located for version x.x.x is in:

<pre>/javadoc/x.x.x</pre>

## Generation

To generate the javadoc, just run `mvn javadoc:javadoc`, then copy the contents of `target/site/apidocs/` to `/javadoc/<version>/`.
Do not forget to set the `svn:mime-type` prop to `text/html` for .html files, `text/css` for css files and `image/gif` for gif files.

# Projects

Other (related) projects, which are **independent** of the current cumulusRDF development are managed as separate projects under:

<pre>/projects</pre>

# Wiki

Wiki pages (like this one) are in the SVN in the folder

<pre>/wiki</pre>