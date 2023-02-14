We are very excited that you want to contribute to this effort! It is people like you that make projects like this successful.

Your first task is to prepare an environment on your computer where you can edit and run the program from source code. Those instructions appear in another section below.

Your second task is to offer back the changes that you make. As with most open source projects, there are two ways to do this. Initially, you can offer changes via pull requests on github. We will commit the code to the repository for you. If you make a lot of contributions, you will be invited to join the project as a full member. This will enable you to commit changes directly.

Keep in mind that code contributed to the project must be free from intellectual property encumbrances. That means that there are no patent issues, that you have not copied it from someone else's work, and that you give the project full permission to publish it under any license.

## Setting up a development environment ##

You need to install the following items:
  * A recent [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (JDK).
  * [Eclipse development platform](http://www.eclipse.org). Pick the standard edition. If you are using a Linux distro that has a good package management system, you can use that to install instead.
  * [Git plugin](http://marketplace.eclipse.org/content/egit-git-team-provider) -- Usually bundled with Eclipse install.
  * [Maven plugin](https://marketplace.eclipse.org/content/eclipse-m2e-maven-support-eclipse-ide) -- Usually bundled with Eclipse install.
  * [CDT plugin](http://www.eclipse.org/cdt), only if you work on the C backend.
  * [PyDev plugin](https://marketplace.eclipse.org/content/pydev-python-ide-eclipse), only if you work on the Python backend.

After you set up Eclipse, prepare a workspace with the source code. The following instructions are merely one way to do this. (If you know Eclipse well enough to have a different preference, then you don't need these instructions!)
  * Clone the repository by following the instructions on the [Source page](https://github.com/frothga/n2a). This step requires a working set of git tools on your system. In the following, this source directory will be called "n2a".
  * Start Eclipse
  * Create a new workspace in the cloned directory (n2a).
  * Click File > Import
  * Click General > Existing Projects into Workspace
  * Select root directory n2a
  * The N2A project should be check-marked. Plugin projects may also be check-marked. Click Finish.
  * In Windows:Preferences:General:Content Types, select "Java Source File" and set Default Encoding to "UTF-8".

The language parser files must be generated before Eclipse can build the project. Right-click on pom.xml and select Run As > Maven generate-sources.

To launch N2A, right-click on gov.sandia.n2a.Main.java and select Run As > Java Application. A new run configuration will be created, which can be subsequently accessed via the green play button in the toolbar.

## Coding Style ##

Any new code should follow our preferred Java formatting style. To prepare Eclipse:
  * Select Window > Preferences > Java > Code Style > Formatter
  * Import n2a/style-java.xml (and accept it as the style)

If you work on the C Backend, then follow similar steps under C/C++ to import n2a/style-cpp.xml

## External Resources ##

### Initial DB ###

The first time the app starts on a given host, it installs a set of base models and examples. These collections exist as separate projects https://github.com/frothga/n2a-repo-base and https://github.com/frothga/n2a-repo-local. These should be checked out under ~n2a/repos. They are embedded in the app as a zip file. Using the command line:

    cd ~/n2a/repos
    zip ../initialDB base/models/* base/references/* local/models/* local/references/*

Note that some Windows-based zip tools cannot handle Unicode characters in the file names. It is best to create this file using the Unix-based zip program.

Copy the resulting initialDB.zip file into N2A/src/gov/sandia/n2a/db. In Eclipse, press F5 to refresh the db package.

### LEMS/NeuroML ###

The LEMS backend uses XML schema files (.xsd) from the LEMS and NeuroML distributions to determine order during export. The latest XSD for each of NeuroML and LEMS should be copied from their respective distributions and placed into N2A/src/gov/sandia/n2a/backend/neuroml. Note that the software can work without these files, but the resulting XML may not be strictly correct.

### Spreadsheet Input ###

MS Excel support is bundled with the Vensim backend. It depends on two external software packages: miniz and pugixml. To add them, download the following items and put them in gov/sandia/n2a/backend/vensim/runtime:

https://pugixml.org -- Get the release zip, unpack, and place these files in runtime:

    LICENSE.md --> update gov/sandia/n2a/ui/settings/licenses/pugixml
    pugixml.cpp
    pugixml.hpp
    pugiconfig.hpp

Uncomment the following defines in pugiconfig.hpp:

    #define PUGIXML_COMPACT
    #define PUGIXML_NO_XPATH
    #define PUGIXML_NO_STL
    #define PUGIXML_NO_EXCEPTIONS
    #define PUGIXML_HEADER_ONLY

https://github.com/richgel999/miniz -- Get the release zip, unpack, and place these files in runtime:

    LICENSE --> update gov/sandia/n2a/ui/settings/licenses/miniz
    miniz.c
    miniz.h

Uncomment the following define in miniz.h:

    #define MINIZ_NO_ARCHIVE_WRITING_APIS

## Building the distribution JAR ##

To construct the jar, right-click on pom.xml and select Run As > Maven build. Enter "package" as the goal. The resulting jar will appear in n2a/target/N2A-{version}.jar.