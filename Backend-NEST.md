This backend is preliminary. Currently, it is used only for importing SONATA models. The goal is to eventually support full import and export to the NEST simulator.

### Metadata Tags ###

These tags appear under "backend.nest".

* children
  - {internal part name} -- A sub-part that gets added to fill out behavior. For example, an after-spike current in the GLIF model is a child part. 
    * {external parameter name} -- A name that appears in the NEST parameter list that should be mapped onto the child part. The internal parameter name will be retrieved from the internal part itself using "param" there.
* param -- A comma-separated list of NEST parameter names which map to this internal parameter. The first one is the default used for export. If blank, the name of this internal parameter is also the NEST name.
* part -- A comma-separated list of NEST part names that map to this internal part. The first one is the default for export. If blank, the name of this internal part is also the NEST name.
* ports
  - {internal part name} -- The synapse part to use when connecting to 
    * {external parameter name} -- A name that appears in the NEST parameter list that should be mapped onto the synapse part. The internal parameter name will be retrieved from the internal synapse part itself using "param" there.