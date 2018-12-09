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

N2A does not have a concept of regimes. The backend will create the state variable called "regime", along with constants named after each regime that appears in the LEMS model. The transition conditions are held as equations under "regime". Variables that appear in the various regimes also have conditional equations, where part of each condition is a test whether "regime" equals a particular constant. It is necessary to follow this pattern strictly in order to get an export back to regimes in LEMS. Note that the motivation for regimes in both LEMS and NineML is to reduce computation to only the relevant dynamics, and to create hybrid discrete/dynamical systems. In practice (as evidenced by the LEMS code for the base NeuroML models), regimes play very little role, and in most cases an equally elegant model can be created without them.

N2A does not have a concept of defined interfaces or private variables, so "export" and "requirement" have no meaning. In general, LEMS makes many fine distinctions between roles that models and variables play that simply are not necessary within N2A. Instead, much of that work is accomplished by the compiler with middle-end analysis. During export to LEMS, the backend compiles the model and uses intermediate results to determine which elements/keywords to use.

### Metadata Tags ###

All tags appear under "backend.lems", so this prefix will not be repeated.

* export=