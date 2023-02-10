Some metadata tags are reserved by either the GUI application or the various backends. This page is a registry of reserved tag names and their semantics. For backends, this page gives general conventions while leaving detailed information to the page associated with each backend.

* backend={backend name} -- Specifies which backend should execute the model. Default is "internal".
  * {backend name} -- Detailed configuration of a specific backend.
    * part={part name} -- Indicates that this part gets special treatment, such as mapping to a prefab component. Once a backend is selected, it is free to interpret part names as it sees fit. This tag is not necessary unless the given backend specifically requires it. The optional name overrides the part name to ensure the backend finds the correct mapping.
    * param={names} -- Indicates that this variable gets special treatment, such as mapping to a parameter of a prefab component. The optional name overrides the variable name. In some case (as specified by the backend) several mappings may be listed, separated by commas.
    * ignore -- Prevents the backend from giving this item special treatment.
* gui -- Tags that affect behavior of the GUI application.
  * arrow -- String specifying arrow type on a connection: arrow, circle, circleFill.
    * straight -- Indicates straight line rather than curved.
  * bounds
    * x, y -- Position of component.
    * width, height -- Size when in closed state.
    * open -- Boolean indicating open/close state of node.
      * width, height -- Size when in open state.
    * parent -- Boolean indicating open/close state when this node is the parent in NODE view.
      * width, height -- Of parent box in NODE view.
  * category -- A comma-separated list of categories under which to list the part. These appear as folders on the left in the Models tab. A category may be specified as a sub-folder using the forward slash. For example: Base/Synapse puts the part in the Synapse folder inside the Base folder. Any depth of folder is possible.
  * icon -- String containing Base64-encoded image data, typically in PNG format. This specifies the image displayed next to the part in an equation tree or the canvas.
  * order -- Names of items inside a part, listed in the order they should appear in the GUI. Any other names appear in alphabetical order after these.
  * pin={pin name} -- All features associated with dataflow-style modeling store their information under this key. When the key exists but has no bindings specified, then it simply exposes this part as a pin of its containiner. Connections are exposed as inputs. Populations are exposed as outputs. If there are bindings specified, then an explicit name indicates that this part should also be exposed as a pin. If an input pin name ends with "#", then this is an "auto-pin". Auto-pins generate a new pin each time a connection is made to it. Those pins replace # with 1,2,3... This is useful when the number of inputs is not known ahead of time.
    * alias -- Name of connection endpoint that gets exposed.
    * topic -- A category of information carried inside the pin. Each pin can hold several topics
    * type -- Indicates the data type for the pin. Used only by the Fugu backend.
    * pass={pin name} -- Sets up a pass-through on a connection part. With a pass-through, a connection to an output pin is forwarded to the input pin. In addition, any variables defined in the connection part override corresponding variables in the connection part that ultimately gets bound to the output pin. This allows, for example, to define a dataflow block that simply applies a weight matrix to the connection.
    * {in/out} -- Specifies bindings for this part. There is an "in" block and an "out" block.
      * {pin name} -- Indicates which pin in the block this item describes.
        * bind={part name} -- Which peer part this pin is connected to.
          * pin={pin name} -- Which pin on the peer part is connected.
        * color -- Specified as an integer or #hex (similar to CSS color names).
        * notes -- Documentation specific to this pin. See the "notes" tag.
        * order -- Position when enumerating pins along the side of a component. Default sort key is the pin name.
    * bounds -- Of the input and output blocks as displayed on a part's canvas.
      * {in/out} -- Specifies the block type.
        * x,y -- Position of the block.
* host -- Specifies which system should execute the model. This is the name you assign in Settings:Hosts, which may be different than the network name. Subkeys specify details such as scheduler parameters, which are interpreted by the specific class as configured in Settings:Hosts. Some of these keys are standardized across Slurm, LSF and MPI.
  * time -- Maximum time the job is expected to run. Specify with UCUM time units (d, h, min).
  * nodes -- Number of compute nodes. Not to be confused with number of tasks or ranks.
  * tasksPerNode
  * cpusPerNode
  * gpusPerNode
* notes -- Documentation for the item. This will sometimes be shown as a tool-tip when the mouse hovers over the item. Synonyms are "note" and "description".