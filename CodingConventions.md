# Coding Conventions

We use checktyle for coding conventions. You can find the currently configured rules [here](https://cumulusrdf.googlecode.com/svn/branches/1.0.1/src/site/dev/cumulus_coding_rules.xml). Those rules are used during automatic builds and developer are strongly required to configure checks in their IDE using the following procedure:

  * Open Eclipse;
  * Window > Preferences > Checkstyle
  * Create a new configuration (New button)
  * In the dialog that appears:
    * Type: Remote Configuration
    * Name: CumulusRDF coding conventions
    * Location: https://cumulusrdf.googlecode.com/svn/branches/1.1.0/src/site/dev/cumulus_coding_rules.xml
  * Confim (Ok button)
  * Select the new configuration row on the table and press "Set as default"
  * Confim (Ok button)
  * Right click on the project and select "Activate Checkstyle"

...probably you will see some warning in the code...don't worry, we are working on that ;)

As described [here](Eclipse.md) there's also a code-formatter configuration that helps a lot.