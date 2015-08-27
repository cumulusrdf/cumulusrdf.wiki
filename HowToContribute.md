# How to Contribute to CumulusRDF

This page describes how to contribute to our cumulusRDF. _We welcome any kind of contribution_ - [feel free to contact us](Support.md), if you have any questions.

For ideas about what you could contribute, please see [our issues list](http://code.google.com/p/cumulusrdf/issues/list).

## Getting the source code

Get the source code on your local machine using an SVN client. Be sure to checkout the correct branch. See also our [SVN layout](SVNLayout.md).

If you prefer (strongly recommended) to use Eclipse for development, there are instructions [here](Eclipse.md).

## Making changes
Before you start, please send a message to the [developer mailing list](http://groups.google.com/group/cumulusrdf-dev-list) or file a new issue [here](http://code.google.com/p/cumulusrdf/issues/list). Describe what you would like to do: this is important in order to understand if a similar task already exists and / or someone is already working on that.

Next, modify the source code but take care about the following point:

  * Do not reformat code unrelated to the bug being fixed (or the task you're doing):
  * Do not comment out code that becomes obsolete after your changes, just remove it;
  * Do not insert comments (//) around each change you make;
  * Do not combine multiple issues in a single patch
  * Coding conventions: check [here](Eclipse.md) and [here](CodingConventions.md). Eclipse can give a great help in this;
  * Make sure all the tests work before your change, and afterwards. If they were working and then stopped, your change broke something..of course we cannot accept that change.
  * Try to submit one or more unit tests that demonstrate and test changes you made;

## Creating a patch
If you are using Eclipse (or an IDE) things are very easy. Just use the "create patch" function of Subeclipse / Subversive and it will create the patch file containing changes
Otherwise, from command line you can

  * See what file have been changed using _svn stat_
  * Add new files to version control using  _svn add <source file>_
  * create the patch using _svn diff > CUMULUS-NNN.patch_ (where NNN is the issue number)

After that, you can attach the file to the corresponding issue and wait for a code review. If you have rush ping the dev list in order to wake up some developer ;)