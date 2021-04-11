This page gives an informal presentation of the Neurons to Algorithms (N2A) modeling language. It is intended to give users an understanding of the behavior they can expect from models they create.

The introduction starts in the next section. For your convenience, here are a few links to more detailed information that you can refer back to after completing the introduction.
- [Types](Language%20Types)
- [Operators](Language%20Operators)
- [Special variables](Language%20Special%20Variables)
- [Functions](Language%20Functions)


## General Concepts ##

A "part" is a collection of metadata and equations which describe the behavior of some object. A part can either be a "compartment" or a "connection". A compartment may be an entire neuron, a segment of a neuron, or any other kind of system component one may wish to describe. A connection may be a synapse between two neurons, a shared surface between two segments of a single neuron, or any other kind of interaction between two system components.

A given part may produce any number of instances within a system. Each instance has a separate and independent set of state variables, which evolve according to the dynamics prescribed by the part's equations. A part may be thought of as a template for stamping out instances. All actual operations during simulation occur on instances.

A "population" is the set of instances associated with a given part. The number of instances is specified by the reserved variable $n. (See the section "Instantiation and Simulation" below for details on the construction of a population.)

Parts may be composed into other parts, and they may form inheritance hierarchies. In this sense, N2A is an object-oriented language. The top-level part that goes to simulation is called a "model". A model may contain several different parts, and each part may define its own $n. This implies that there may be hierarchical production of populations. That is, each instance in a population may itself contain sub-populations, associated with sub-parts.

A set of equations defines a part, and that is the full extent of the N2A language. Every statement has the same basic form:

    <variable> = <expression> @ <condition> # <comment>

For example:

    a = b + 10

This equation brings the state variable "a" into existence, and describes how it changes over time. In particular, it is always 10 greater than "b".

Equations may be of roughly three basic types. A constant is known before execution starts and never changes. A regular variable receives its value from the expression, and generally changes during the simulation. A differential equation is like a regular variable, but implicitly creates an integrated value as well. Differential equations are always with respect to time. Example:

    a = 10      # constant a
    b = a * v   # variable b
    v' = c * g  # differential equation v', which implicitly creates integrated value v

An equation set describes how the state of a part changes at a given instant in time. All equations are evaluated at the same moment, in parallel. This implies that there is no ordering among the equations. One equation cannot build on the results of another at that instant in time. For example:

    a = c + 1
    b = a + 1
    c = b + 1

Suppose that before the cycle all three variables are 0. After the cycle, all three variables are 1. After the next cycle, all three variables are 2, and so on.

The simulator determines how much time has transpired since the last evaluation. Any differential equations are integrated over that interval, and the results are available at the moment the equation set is processed.


## Multiline Equations ##

The rule is "one variable, one equation". During a given update cycle, only one equation in a given part instance can change a variable. However, multiple instances from multiple part types can write the same variable in a given cycle.

**Combining Operator** – A connection modifies values within the parts it connects. This implies that a variable may be modified by more than one equation set during a given update cycle. The connection may simply assign a value, but since all evaluation is unordered this may or may not be the final value of the variable. Alternately, the connection could add some amount to an accumulated value using the append operator "=+". Any variable touched by an append operator becomes a sum. A sum is set to 0 at the start of an update cycle and accumulates value from all equations that address it. Note in particular that the meaning of =+ is different from += in C-like programming languages. It _cannot_ be used as a shortcut for "a = a + b"!

Combining operators are commonly called "reductions". They allow values to accumulate asynchronously, with the new value becoming visible after the host instance's update cycle. Other combining operators include product (=*), quotient (=/), minimum (=<) and maximum (=>).

**Conditional Evaluation** – Sometimes an equation may take several different forms, depending on the state of other variables. Example:

    sgn =  1 @ x > 0
    sgn = -1 @ x < 0
    sgn = 0

In this example, x is a state variable somewhere else in the equation set, and we are determining its sign.

The expression after the @ is evaluated for each line that defines the same variable. If several are non-zero, then one will be chosen in a simulator-specific fashion. Examples of choice methods include picking a different one at random during each cycle, or always executing the first one. Avoid relying on any particular choice method. It is best to ensure that the conditions are mutually exclusive. There are three weak guarantees about order:
- Default -- At most one line may have an empty @ expression. The unconditional line will be evaluated last. If no such line exists, then it is possible for no equation to execute for the given variable during the current cycle.
- $init -- Any line containing $init in the @ expression will evaluate ahead of any line that does not. A line with "@$init" as the only condition will evaluate last of all the $init lines, effectively the default equation during the init cycle.
- $connect -- Lines conditioned on $connect will evaluated ahead of lines conditioned on $init. A line conditioned only on $connect will be the default equation during connection tests.

The reserved variable $init is set to 1 when a part is instantiated, and becomes 0 after its equation set is first evaluated. This allows initial values to be expressed as part of the equation set. Example:

    V’ = g / C
    V  = -72  @ $init  # V is integrated V’, except on first cycle

Another use of @ is to evaluate equations at specific places or times in the simulation. This can provide a simple way to create input patterns. Examples:

    # Note: $t is current simulated time
    a = 10 @ 0.9 < $t && $t < 1  # only during a certain period
    b = 5  @ $xyz == [5;5;0]     # only at a certain place

    # Initialize c to 5, except at one place in the population.
    # The first line is treated as the default during init,
    # so the second line is given precedence.
    c = 5 @ $init
    c = 10 @ $init && $xyz == [2;1;0]

**Temporaries** – It is sometimes useful to define values that are not held in the state of a part. That is, you do not want to consume memory storing the value between updates. Instead you want to calculate it each time for use in other expressions. Using the temporary assignment operator "=:" keeps a variable out of the part’s state. Example:

    a =: b + c
    e =  a + d  # equivalent to b + c + d
    g =  a + f  # equivalent to b + c + f

Temporaries can be thought of as local variables in an update function. They are evaluated only when they are referenced by other equations. A temporary is only evaluated once per cycle, and the value is not stored between cycles. Temporaries must not form a cyclic dependency among themselves, but they may have cyclic dependencies with state variables. Temporaries are not visible outside the local equation set, so other parts cannot reference them.

A simulator backend should automatically find sub-expressions within the equation set and factor them out to minimize computation. Thus it is not necessary to identify temporaries solely for the sake of optimization.


## Combining Parts ##

A model may incorporate other models. When it does so, all the equations from the source model must be combined into a single namespace within the destination model. This may happen in two ways: inheritance and inclusion.

When a model is _inherited_, all its equations are appended to the child model directly. If a variable is defined in both the parent and the child, then the child equation overrides the parent. If multiple models are inherited that define the same variable, and the child does not otherwise override it, the first parent to define the equation dominates. In the case of triangle inheritance (where C inherits from A and from B, both of which inherit from P), the equations from P will appear only once in C.

A model may have sub-parts, each of which can define a distinct population at run-time. Each sub-part lives in a separate namespace under the containing model. (See the model "Example Hodgkin-Huxley Cable" that comes with the software.) A sub-part may itself inherit from other models. Since these append equations only to the sub-part, this is called _inclusion_.

If a sub-part references a variable but does not define it, then the containing part must provide it. The simulator will attempt to resolve a name in the local namespace first. If that fails, it will search in the containing namespace, and on up the hierarchy until the name is found.

In some cases, a variable may be defined in both the included set and the containing set. If you wish to force resolution up to the containing set, prepend the special namespace "$up" to the variable name. Alternately, you can explicitly prepend the containing namespace to the variable, but this is only possible when that namespace is known ahead of time. Some parts (such as ion channels) may be included in many different containers with many different names. The special namespace $up makes it possible to force resolution up the containment hierarchy without knowing those names.

A model can override one or all the conditional equations associated with a given variable in a part that is inherited or included. Example

    # In model "Bob":
    sgn =  1 @ x > 0
    sgn = -1 @ x < 0
    sgn = 0

    # In model "Sue":
    $inherit=Bob
    sgn = 22 @ x > 0

    # Sue's effective equation set after applying inheritance
    $inherit=Bob
    sgn = 22 @ x > 0  # override
    sgn = -1 @ x < 0
    sgn = 0

Inheritance and inclusion make the construction of large models easy. The N2A software comes bundled with "Example Hodgkin-Huxley Cable", which illustrates these concepts. "Cell Hodgkin-Huxley" functions as both a point neuron and a Hodgkin-Huxley (HH) compartment. It inherits the base model "Compartment", which defines passive compartment equations. HH then includes two ion channels to give full dynamics. The example cable model includes the HH compartment and a voltage-coupling connection to make a complete model.


## Instantiation and Simulation ##

This section describes a fairly specific procedure for simulation which is true mainly of the reference backend. The purpose is to make the intended semantics clear, rather than to overly constrain how other backends behave. Simulation is on a "best effort" basis. A simulator should always try to run its closest approximation of the written model. It should provide warnings when the model contains elements that can’t be simulated according to these expectations. A simulator should only terminate with an error if the model is truly impossible to run, even in some limited form.

N2A reserves some variables to have special meaning during the instantiation of parts. All reserved variables start with the dollar-sign ($). These variables never resolve up the containment hierarchy, but instead have well-defined default values.

Before simulation, N2A fully expands the equation set for a model, processing all $inherit values.

The equations of an instance are evaluated immediately when it is first created. Then a full time-step will go by before another evaluation. During the very first cycle of a simulation, parts are instantiated while $t is still 0. Thus most instances will execute their init cycle when $t is 0, and their first non-init cycle after $t advances by $t'. Some instances may be created later, in which case $t will contain the current time. In either case, $t' will contain the default time-step size for the new instance. During the init cycle, all other variables contain 0 except for $index and $init.

The time-sequence for a simulation is:

    $t = 0
        instantiate new parts based on $n
            evaluate each equation set with $init=1
        instantiate connections induced by new parts, and evaluate each equation set as above
    $t += $t'
        evaluate all current equation sets with $init=0
        if any additional parts are created, evaluate them with $init=1
    $t += $t' ...

The detailed procedure for generating new instances in a population is:

    for i = (previous value of $n) to (new value of $n-1)
        Create a new instance of the part
        Set all variables and implicit integrands to zero
        Assign $index from pool of available numbers, else set $index = i
        Evaluate equations with $init=1

At init time there is an exception to the orderless evaluation rule. Only during this first cycle, values assigned to variables are immediately visible, as if they were all temporaries. The compiler automatically sequences equations in dependency order to maximize spread of information through the set. The goal is to fully initialize the set in a single pass. However, cyclic dependencies could require more than one simulation step to initialize.

The procedure for creating connections is:

    Generate all possible tuples of endpoints for connection C in which at least one endpoint is new
        Determine C.$xyz, the spatial position of the connection object itself
        Filter each endpoint population A, using distance |C.$xyz - A.$project|
            Select $k nearest parts
            Select parts within $radius of projected position
    For each generated tuple
        For each endpoint instance A, if (connections of this type to A) >= A.$max, then skip remaining tuples that include A
        if $p > random draw with uniform distribution in [0,1)
            Create new instance of connection

The procedure repeats as necessary until every A has connections >= A.$min.

Sometimes a population connects to itself. This raises the question of whether an individual instance can connect to itself (an autapse), or only to its neighbors. To test whether both ends of a connection are the same instance, compare their aliases. For example:

    $p = A != B  # only true if A and B refer to different instances