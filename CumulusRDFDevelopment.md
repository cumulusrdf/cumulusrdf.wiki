# Working with CumulusRDF under Eclipse

Here are the instructions for setting up the CumulusRDF development environment in Eclipse. The guide is unaware about a specific
version of Eclipse.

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
  * Create a new repository. See [here](http://code.google.com/p/cumulusrdf/source/checkout);
  * Right click on the folder that hosts the source code and select "Checkout as Maven project". If you don't have such item, then simply checkout as Java project.
  * After project has been created on your local workspace, in case you checked out as a simple Java project, you can add Maven nature.

Now Eclipse is configured.

## Build CumulusRDF

  * Right click on the project folder and select Run as > Maven install

That will

  * build CumulusRDF;
  * run the whole test suite;
  * run coding convention checks;
  * produce cobertura test coverage reports;
  * install the cumulusrdf-xyz artifact on your local repository.

# Coding Conventions

We use checktyle for coding convention. You can find the currently configured rules [here](https://cumulusrdf.googlecode.com/svn/branches/1.0.1/src/site/dev/cumulus_coding_rules.xml). Those rules are used during automatic builds and developer are strongly required to configure checks in their IDE using the following procedure:

  * Open Eclipse;
  * Window > Preferences > Checkstyle
  * Create a new configuration (New button)
  * In the dialog that appears:
    * Type: Remote Configuration
    * Name: CumulusRDF coding conventions
    * Location: https://cumulusrdf.googlecode.com/svn/branches/1.0.1/src/site/dev/cumulus_coding_rules.xml
  * Confim (Ok button)
  * Select the new configuration row on the table and press "Set as default"
  * Confim (Ok button)
  * Right click on the project and select "Activate Checkstyle"

...probably you will see some warning in the code...don't worry, we are working on that ;)
