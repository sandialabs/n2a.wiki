This is an informal presentation of the Neurons to Algorithms (N2A) modeling language. It is intended to give users an understanding of the behavior they can expect from models they create.

Reference pages:
- [Types](LanguageTypes)
- [Operators](LanguageOperators)
- [Special variables](LanguageSpecialVariables)
- [Functions](LanguageFunctions)


## General Concepts ##

A "part" is a collection of metadata and equations which describe the behavior of some system. Parts may be composed into other parts, and they may form inheritance hierarchies. In this sense, N2A is an object-oriented language. The top-level part that goes to simulation is called a "model".

A part can either be a "compartment" or a "connection". A compartment may be an entire neuron, a segment of a neuron, or any other kind of system component one may wish to describe. A connection may be a synapse between two neurons, a shared surface between two segments of a single neuron, or any other kind of interaction between two system components.

A given part may produce any number of instances within a system. Each instance has a separate and independent set of state variables, which evolve according to the dynamics prescribed by the part's equations. A part may be thought of as a template for stamping out instances. All actual operations during simulation occur on instances.

A "population" is the set of instances associated with a given part. The number of instances is specified by the reserved variable $n. (See the section "Instantiation and Simulation" below for details on the construction of a population.)  A model may contain several different parts, and each part may define its own $n. This implies that there may be hierarchical production of populations. That is, each instance in a population may itself contain sub-populations, associated with sub-parts.

A set of equations defines a part, and that is the full extent of the N2A language. Every statement has the same basic form:

    <variable> = <expression> @ <condition> // <comment>

For example:

    a = b + 10

This equation brings the state variable "a" into existence, and describes how it changes over time. In particular, it is always 10 greater than "b".

Equations may be of roughly three basic types. A constant is known before execution starts and never changes. A regular variable receives its value from the expression, and generally changes during the simulation. A differential equation is like a regular variable, but implicitly creates an integrated value as well. Differential equations are always with respect to time. Example:

    a = 10      // constant a
    b = a * v   // variable b
    v' = c * g  // differential equation v', which implicitly creates integrated value v

An equation set describes how the state of a part changes at a given instant in time. All equations are evaluated at the same moment, in parallel. This implies that there is no ordering among the equations. One equation cannot build on the results of another at that instant in time. (However, see "Multiline Equations" below for a relaxation of this rule.)  For example:

    a = c + 1
    b = a + 1
    c = b + 1

Before the first evaluation of this set, all three variables are initialized to zero. After the first evaluation, all three variables are 1. After the second evaluation, all three variables are 2, and so on.

The simulator determines how much time has transpired since the last evaluation. Any differential equations are integrated over that interval, and the results are available at the moment the equation set is processed.


## Multiline Equations ##

The rule is "one variable, one equation". During a given update cycle, only one equation in a given equation set can change a variable. However, there are a number of useful expressions that appear to contradict this.

**Combining Operator** – A connection modifies values within the parts it connects. This implies that a variable may be addressed by more than one equation set during a given update cycle. The connection may simply assign a value, but since all evaluation is unordered this may or may not be the final value of the variable. Alternately, the connection could add some amount to an accumulated value using the append operator "=+". Any variable touched by an append operator becomes a sum. A sum is set to 0 at the start of an update cycle and accumulates value from all equations that address it. Note in particular that the meaning of =+ is different from += in C-like programming languages. It _cannot_ be used as a shortcut for "a = a + b"!

Combining operators are commonly called "reductions". They allow values to accumulate asynchronously, with the new value becoming visible after the host instance's update cycle. Other combining operators include product (=*), quotient (=/), minimum (=<) and maximum (=>).

**Conditional Evaluation** – Sometimes an equation may take several different forms, depending on the state of other variables. Example:

    sgn =  1 @ x > 0
    sgn = -1 @ x < 0
    sgn = 0

In this example, x is a state variable somewhere else in the equation set, and we are determining its sign.

The expression after the @ is evaluated for each line that defines the same variable. If several are non-zero, then one will be chosen in a simulator-specific fashion. Examples of choice methods include picking a different one at random during each cycle, or always executing the first one. Avoid relying on any particular choice method. It is best to ensure that the conditions are mutually exclusive. There are two weak guarantees about order:
- Default -- At most one line may have an empty @ expression. The unconditional line will be evaluated last. If no such line exists, then it is possible for no equation to execute for the given variable during the current cycle.
- $init -- Any line containing $init in the @ expression will evaluate ahead of any line that does not. A line with "@$init" as the only condition will evaluate last of all the $init lines, effectively the default equation during the init cycle.

The reserved variable $init is set to 1 when a part is instantiated, and becomes 0 after its equation set is first evaluated. This allows initial values to be expressed as part of the equation set. Example:

    V’ = g / C
    V  = -72  @ $init  // V is integrated V’, except on first cycle

Another use of @ is to evaluate equations at specific places or times in the simulation. This can provide a simple way to create input patterns. Examples:

    // Note: $t is current simulated time
    a = 10 @ 0.9 < $t && $t < 1  // only during a certain period
    b = 5  @ $xyz == [5;5;0]     // only at a certain place

    // Initialize c to 5, except at one place in the population.
    // The first line is treated as the default during init,
    // so the second line is given precedence.
    c = 5 @ $init
    c = 10 @ $init && $xyz == [2;1;0]

**Temporaries** – It is sometimes useful to define values that are not part of the state of a part. That is, you do not want to consume memory storing the value between updates. Instead you want to calculate each time for use in other expressions. Using the temporary assignment operator "=:" keeps a variable out of the part’s state. Example:

    a =: b + c
    e =  a + d  // equivalent to b + c + d
    g =  a + f  // equivalent to b + c + f

Temporaries are evaluated only when they are referenced by other equations. A temporary is only evaluated once per cycle, and the value is not stored between cycles. Temporaries must not form a cyclic dependency. Connections may not reference temporaries in other parts.

A simulator backend should automatically find sub-expressions within the equation set and factor them out to minimize computation. Thus it is not necessary to identify temporaries solely for the sake of optimization.


## Combining Parts ##

A model may incorporate other models. When it does so, all the equations from the source model must be combined into a single namespace within the destination model. This may happen in two ways: inheritance and inclusion.

When a model is _inherited_, all its equations are appended to the child model directly. If a variable is defined in both the parent and the child, then the child equation overrides the parent. If multiple models are inherited that define the same variable, and the child does not otherwise override it, the first parent to define the equation dominates. In the case of triangle inheritance (where C inherits from A and from B, both of which inherit from P), the equations from P will appear only once in C.

A model may have a sub-parts, each of which can define a distinct population at run-time. Each sub-part lives in a separate namespace under the containing model. See the Hodgkin-Huxley cable model below for an example using ion channels. A sub-part may itself inherit from other models. Since these add only to the sub-part, this is called _inclusion_.

If a sub-part references a variable but does not define it, then the containing part must provide it. The simulator will attempt to resolve a name in the local namespace first. If that fails, it will search in the containing namespace, and on up the hierarchy until the name is found.

In some cases, a variable may be defined in both the included set and the containing set. If you wish to force resolution up to the containing set, prepend the special namespace "$up" to the variable name. Alternately, you can explicitly prepend the containing namespace to the variable, but this is only possible when that namespace is known ahead of time. Some parts (such as ion channels) may be included in many different containers with many different names. The special namespace $up makes it possible to force resolution up the containment hierarchy without knowing those names.

A model can override one or all the conditional equations associated with a given variable in a part that is inherited or included. Example

    // In model "Bob":
    sgn =  1 @ x > 0
    sgn = -1 @ x < 0
    sgn = 0

    // In model "Sue":
    $inherit="Bob"
    sgn = 22 @ x > 0  // replaces sgn = 1 @ x > 0

Inheritance and inclusion make the construction of large models easy. The N2A software comes bundled with "Example Hodgkin-Huxley Cable", which illustrates these concepts. "Neuron Hodgkin-Huxley" functions as both a point neuron and a Hodgkin-Huxley (HH) compartment. It inherits the base model "Neuron", which defines passive compartment equations, then includes two ion channels to give full dynamics. The example cable model includes the HH compartment and a voltage-coupling connection to make a complete model.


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
    $t += $t' …

The procedure for generating new instances in a population is:

    For i = (previous value of $n) to (new value of $n-1)
        Create a new instance of the part
        Set all variables and implicit integrands to zero
        Assign $index from pool of available numbers, else set $index = i
        Set $init = 1
        Evaluate $ equations
        Evaluate non-$ equations
        Set $init = 0

Some equation sets will assign a value to $xyz, giving the new instance a location in space. When $variables are evaluated at init time, only $index and $init are defined. If any initialization depends on the results of other initializations, then it is necessary to organize your equation set to use temporaries. Such temporary variables should not be prefixed with $.

At init time there is an exception to the instantaneous evaluation rule. $variables are evaluated first, then their values are made available to the non-$ equations. Furthermore, for connections, $xyz is explicitly evaluated for spatial filtering, so it is available when $p is evaluated.

The procedure for creating connections is:

    Select an arbitrary population to iterate over in the outer loop. (Call its instances “A”.)
    For each newly created A in “from” population
        Filter subset of “to” population B (criteria ANDed together):
            Select $k nearest parts
            Select parts within $radius of projected position
        Permute the subset of B, such that each A is paired with a different ordering
        For each B in subset
            If (connections of this type to A) >= A.$max, then stop iterating
            If (connections of this type to B) >= B.$max, then skip to next B
            if $p > random draw with uniform distribution in [0,1)
                Create new instance of connection
    For each old A in the “from” population
        Do same as above, but only interact with newly created B in other population

Parts of the above procedure repeat as necessary until every A has connections >= A.$min and every B has connections >= B.$min. However, it is possible to specify a network where all members of one population reach their $max before all members of the other reach their $min. In this case, the simulation will continue with $min unfulfilled.

Sometimes a population connects to itself. This raises the question of whether an individual instance can connect to itself (an autapse), or only to its neighbors. To test whether both ends of a connection are the same instance, compare their aliases. For example:

    $p = A != B  // only true if A and B refer to different instances