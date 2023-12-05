The app normally starts up a graphical user interface (GUI) that supports editing and running models. In some circumstances, you may want to use the app as a command-line utility without starting up the GUI. Once the utility work is completed, the app exits. If you specify more than one utility function, only one of them will be executed. The utility functions are indicated in **bold** below. Other options modify the app behavior when running either the GUI or a utility function.

* -csv -- For single simulation, converts output into standard comma-sparated-value (CSV) format. For study, outputs list of completed jobs in CSV format.
* -**import**={path} -- Reads the file specified by path and imports the model, reference, or other data. The method of import is determined automatically from the file contents.
* -**install** -- Unpacks the C and Python backend code into ~n2a/backend. This includes utility classes that you can use in other software projects, particularly for accessing model and output files.
* -param={path} -- Read a file of command-line arguments. Each argument is on a separate line. The contents of the file is not subject to shell parsing, so it allows more freedom to use certain characters.
* -plugin={name} -- Specifies a plugin class for explicit loading. Use a separate -plugin argument for each class. Note that any jar files in ~n2a/plugins will be loaded automatically using Java SPI, so they do not need to be listed.
* -pluginDir={path} -- Adds a directory to the plugin search path. Use a separate -pluginDir argument for each directory.
* -**run**={model} -- Runs a simulation in headless mode. The named model must exist in the current repository structure. Treats the current working directory (CWD) as the job directory.
* -**study**={model} -- Runs multiple simulations as part of a systematic study as specified by $meta.study tags contained in the model.
* {keypath}={value} -- Any command-line argument that does not start with a dash is treated as a model override. This is used in conjunction with -run. The keypath is a dot-seperated list of names that specify the exact model element. The element gets set to value. This can be used to change an equation or some parameter. It can also be used to set the host or backend on which the model runs:
  - $meta.backend=c
  - $meta.host=remote-system