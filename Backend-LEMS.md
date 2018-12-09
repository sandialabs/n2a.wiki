The LEMS backend provides the following services:

* Import/Export LEMS and NeuroML models
* Execute models via jNeuroML

Import/export is available by clicking on icons in the Models tab. The backend automatically chooses between LEMS and NeuroML based on features used in the model. Import/export does not require any external software.

On the other hand, jNeuroML is needed to execute the model with a LEMS interpreter or to translate the model to another simulator such as [NEURON](Backend%20NEURON). To use it:

* [Download](https://github.com/NeuroML/jNeuroML/releases) the latest version of jnml and set it up following the instructions on the project page.
* Configure N2A by going to the Settings:Backend NeuroML tab and entering the path to jnml.

## Import/Export ##

Because import/export is where all the power of the LEMS/NeuroML backend resides, the rest of this page discusses some of the details from a user perspective. While an exported model will never match its original import exactly, the backend attempts to preserve function and naming of elements. It should be possible to round-trip a model through N2A without losing any information. Some of this information gets stored in $metadata tags because it is not directly relevant to N2A. The names and semantics of tags are listed below. You can use them to edit or compose new LEMS models via N2A.

LEMS and N2A are roughly equivalent in expressive power. However, one major difference is that LEMS resolves names at run time (late binding) while N2A resolves names at compile time (early binding). The backend has difficulty importing models which rely on runtime context to resolve names. It makes a best guess based on known compatible components, but in some cases you may have to correct the import by hand. In those cases, and extra metadata tag is added with a warning message.