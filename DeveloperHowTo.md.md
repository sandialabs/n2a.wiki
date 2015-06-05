# Contributing Code #

We are very excited that you want to contribute to this effort! It is people like you that make projects like this successful. Thank you!

Your first task is to prepare an environment on your computer where you can edit and run the product from source code. Those instructions appear in another section below.

Your second task is to offer back the changes that you make. As with most open source projects, there are two ways to do this. Initially, you can offer "patches" via email to any of the project members listed on the home page. We will commit the code to the repository for you. If you make a lot of contributions, you will be invited to join the project as a full member. This will enable you to commit changes directly.

Keep in mind that code contributed to the project must be free of **all** intellectual property encumbrances. That means that there are no patent issues, that you have not copied them from someone else's work, and that you give the project full permission to publish them under any license.

## Setting up a development environment ##

You need to install the following items:
  * [Eclipse development platform](http://www.eclipse.org). Pick the standard edition. Install this first before grabbing any of the following plug-ins, because you will be able to drag-and-drop them from their respective pages right into a running Eclipse window. If you are using a Linux distro that has a good package management system, you can use that to install instead. For example, in Fedora Core you can use the graphical "Software" tool to select and install Eclipse.
  * [Mercurial plug-in](http://marketplace.eclipse.org/content/mercurialeclipse)
  * [CDT](http://www.eclipse.org/cdt), only if you plan to work on the C-backend.

After you set up Eclipse, prepare a workspace with the source code. The following instructions are merely one way to do this. (If you know Eclipse well enough to have a different preference, then you don't need these instructions!)
  * Clone the repository by following the instructions on the [Source tab](http://code.google.com/p/n2a/source/checkout).
  * Download the [bundle of external libraries](http://sourceforge.net/projects/n2a/files/Developer%20Resources/externalLibs.zip/download) and expand it at the top-level of the n2a source tree.
  * Start Eclipse
  * Create a new workspace in the cloned directory (n2a).
  * Select File : Import
  * Select Mercurial > Projects from Local Mercurial Repository
  * Locate the n2a directory.
  * Accept defaults for the remainder of the dialogs.

The ApplicationBundle project provides a compact way to launch N2A from within Eclipse. Access it through Run Configurations... > Java Application >  and click Run from there. After this it should show up in the shortcut list when you click the run button.


## Building the distribution JAR ##

The distribution n2a.jar carries data to populate a new database when a user first starts using the tool. Currently this is not included in source control because it is a large file whose contents is not yet well-determined. Download the [initial database](http://sourceforge.net/projects/n2a/files/Developer%20Resources/initialDB.gz/download) separately and expand the file in n2a/UMFPlatform/src/gov/sandia/umf/platform.

To construct the jar: left-click on ApplicationBundle and select Export. Select Java/Runnable JAR File as the type and click Next. Launch configuration should be "N2A - ApplicationBundle". Library handling should be "Package required libraries into generated JAR". Don't worry about compilation warnings.


## Sending patches using Mercurial ##

(more coming)


## Coding Style ##

Any new code should follow our preferred Java formatting style. To prepare Eclipse:
  * Select Window > Preferences > Java > Code Style > Formatter
  * Import n2a/style-java.xml (and accept it as the style)

If you work on the C Backend, then follow similar steps to import n2a/style-cpp.xml