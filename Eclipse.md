# Working with CumulusRDF under Eclipse

Here are the instructions for setting up the CumulusRDF development environment in Eclipse. The guide is unaware about a specific version of Eclipse. Tested Eclipse versions include: **3.6.2**, ...

## Required software

  * JDK 1.6.x, preferably from Oracle
  * Eclipse
  * Subclipse / Subversive plugin for SVN access
  * m2e (Maven plugin for Eclipse)
  * m2e SVN team provider (actually this is optional, you can give a Maven nature to the project later)
  * [eCobertura](https://marketplace.eclipse.org/content/ecobertura)
  * [Checkstyle plugin](http://eclipse-cs.sourceforge.net/)

## Configure Eclipse

  * Create a new workspace, name it cumulus-rdf;
  * Open the SVN Repository Exploring perspective that comes with Subversive / Subclipse;
  * Check out our SVN. See [cumulusRDF SVN](SVNLayout.md)
  * Right click on the folder that hosts the source code and select "Checkout as Maven project". If you don't have such item, then simply checkout as Java project.
  * After project has been created on your local workspace, in case you checked out as a simple Java project, you can add Maven nature.
  * As additional step, especially if you would like to contribute, is strongly recommended
    * Window > Preferences > Java > Formatter > Import
    * Click the browse button and select the file in the workspace under src/site/dev/cumulus-eclipse-code-formatter.xml
    * Window > Prefernces > Java > Editor > Save Actions
    * Check "Perform the selected action on save"
    * Check "Format source code"
    * Check "Format edited lines"
    * Leave other options as they are

Now Eclipse is configured.