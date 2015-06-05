# Language Overview #

This is an informal presentation of the Neurons to Algorithms (N2A) modeling language. It is intended to give users an understanding of the behavior they can expect from models they create.

Reference pages:<br>
<a href='LanguageTypes.md'>Types</a><br>
<a href='LanguageOperators.md'>Operators</a><br>
<a href='LanguageSpecialVariables.md'>Special variables</a><br>
<a href='LanguageFunctions.md'>Functions</a>

<h2>General Concepts</h2>

A "part" is a collection of metadata and equations which describe the behavior of some system. Parts may be composed into other parts, and they may form inheritance hierarchies. In this sense, N2A is an object-oriented language. The top-level part that goes to simulation is called a "model".<br>
<br>
A part can either be a "compartment" or a "connection". A compartment may be an entire neuron, a segment of a neuron, or any other kind of system component one may wish to describe. A connection may be a synapse between two neurons, a shared surface between two segments of a single neuron, or any other kind of interaction between two system components.<br>
<br>
A given part may produce any number of instances within a system. Each instance has a separate and independent set of state variables, which evolve according to the dynamics prescribed by the part's equations. A part may be thought of as a template for stamping out instances. Sometimes this document conflates "part" and "instance", but keep in mind that all actual operations must occur on instances during simulation.<br>
<br>
A set of equations defines a part, and that is the full extent of the N2A language. Every statement has the same basic form:<br>
<pre>
<variable> = <expression> @ <condition> // <comment><br>
</pre>
For example:<br>
<pre>
a = b + 10<br>
</pre>
This equation brings the state variable "a" into existence, and describes how it changes over time. In particular, it is always 10 greater than "b".<br>
<br>
Equations may be of roughly three basic types. A constant is known before execution starts and never changes. A regular variable receives its value from the expression, and generally changes during the simulation. A differential equation is like a regular variable, but implicitly creates an integrated value as well. Differential equations are always with respect to time. Example:<br>
<pre>
a = 10      // constant a<br>
b = a * v   // variable b<br>
v' = c * g  // differential equation v', which implicitly creates integrated value v<br>
</pre>

An equation set describes how the state of a part changes at a given instant in time. All equations are evaluated at the same moment, in parallel. This implies that there is no ordering among the equations. One equation cannot build on the results of another at that instant in time. (However, see "Multiline Equations" below for a relaxation of this rule.)  For example:<br>
<pre>
a = c + 1<br>
b = a + 1<br>
c = b + 1<br>
</pre>
Before the first evaluation of this set, all three variables are initialized to zero. After the first evaluation, all three variables are 1. After the second evaluation, all three variables are 2, and so on.<br>
<br>
The simulator determines how much time has transpired since the last evaluation. (That quantity is available in the special variable $dt.) Any differential equations are integrated over that interval, and the results are available at the moment the equation set is processed.<br>
<br>
<h2>Multiline Equations</h2>

The rule is "one variable, one equation". During a given update cycle, only one equation in a given equation set can change a variable. However, there are a number of useful expressions that appear to contradict this.<br>
<br>
<b>Append Operator</b> – A connection modifies values within the parts it connects. This implies that a variable may be addressed by more than one equation set during a given update. The connection may simply assign a value, but since all evaluation is unordered this may or may not be the final value of the variable. Alternately, the connection could add some amount to the value that is already there using the append operator "+=". (See "Combining Parts" below for an example using this operator.) Any variable touched by an append operator becomes a sum. A sum is set to 0 at the start of an update cycle and accumulates value from all equations that address it. Note in particular that the meaning of += is different from C-like programming languages. It cannot be used as a shortcut for "a = a + b"!<br>
<br>
<b>Conditional Evaluation</b> – Sometimes an equation may take several different forms, depending on the state of other variables. Example:<br>
<pre>
sgn =  1 @ x > 0<br>
sgn = -1 @ x < 0<br>
sgn = 0<br>
</pre>
In this example, x is a state variable somewhere else in the equation set, and we are determining its sign.<br>
<br>
The expression after the @ is evaluated for each line that defines the same variable. If several are non-zero, then one will be chosen in a simulator-specific fashion. Examples of choice methods include picking a different one at random during each update, or always executing the first one. A user should not rely on any particular choice method. It is best to ensure that the conditions are mutually exclusive. A line with no @ is the default expression. If all @ expressions evaluate to zero, then the default is executed. If no default is provided, then nothing is executed. During the init cycle, a line with simply "@ $init" is treated as the default equation, and takes precedence over a line with no @ expression.<br>
<br>
The reserved variable $init is set to 1 when a part is instantiated, and becomes 0 after its equation set is first evaluated. This allows initial values to be expressed as part of the equation set. Example:<br>
<pre>
V’ = g / C<br>
V  = -72  @ $init  // V is integrated V’, except on first cycle<br>
</pre>

Another use of @ is to evaluate equations at specific places or times in the simulation. This can provide a simple way to create input patterns. Examples:<br>
<pre>
// Note: $t is current simulated time<br>
a = 10 @ 0.9 < $t && $t < 1  // only during a certain period<br>
b = 5  @ $xyz == [5;5;0]     // only at a certain place<br>
<br>
// Initialize c to 5, except at one place in the population.<br>
// The first line is treated as the default during init,<br>
// so the second line is given precedence.<br>
c = 5 @ $init<br>
c = 10 @ $init && $xyz == [2;1;0]<br>
</pre>

<b>Temporaries</b> – It is sometimes useful to define values that are not part of the state of a part. That is, you do not want to consume memory storing the value between updates. Instead you want to calculate each time for use in other expressions. Using the temporary assignment operator ":=" keeps a variable out of the part’s state. Example:<br>
<pre>
a := b + c<br>
e  = a + d  // equivalent to b + c + d<br>
g  = a + f  // equivalent to b + c + f<br>
</pre>
Temporaries are evaluated only when they are referenced by other equations. A temporary is only evaluated once per cycle, and the value is not stored between cycles. Temporaries must not form a cyclic dependency. Connections may not reference temporaries in other parts.<br>
<br>
A simulator backend should automatically find sub-expressions within the equation set and factor them out to minimize computation. Thus it is not necessary to identify temporaries solely for the sake of optimization.<br>
<br>
<h2>Combining Parts</h2>

A model may incorporate other models. When it does so, all the equations from the source model must be combined into a single namespace within the destination model. This may happen in two ways: inheritance and inclusion. These are defined below, followed by an extended example.<br>
<br>
When a model is <i>inherited</i>, all its equations are appended to the child model directly. If a variable is defined in both the parent and the child, then the child equation overrides the parent. If multiple models are inherited that define the same variable, and the child does not otherwise override it, one of the parent equations is chosen in an arbitrary way. The user should have no expectations about precedence. In the case of triangle inheritance (where C inherits from A and from B, both of which inherit from P), the equations from P will appear only once in C.<br>
<br>
When a model is <i>included</i> as a part, a prefix is added to each variable defined in the part. This creates a sub-namespace that contains the equations from the part. The containing model may also define variables in that sub-namespace, and these override variables coming from the part.<br>
<br>
If the included part references a variable but does not define it, then the containing part must provide it. The simulator will attempt to resolve a name in the local namespace first. If that fails, it will search in the containing namespace, and on up the hierarchy until the name is found.<br>
<br>
In some cases, a variable may be defined in both the included set and the containing set. If you wish to force resolution up to the containing set, prepend the special namespace "$up" to the variable name. Alternately, you can explicitly prepend the containing namespace to the variable, but this is only possible when that namespace is known ahead of time. Some parts (such as ion channels) may be included in many different containers with many different names. The special namespace $up makes it possible to force resolution up the containment hierarchy without knowing those names.<br>
<br>
A model can override one or all the conditional equations associated with a given variable in a part that is inherited or included. If the model contains an equation with the right prefix and variable name but no @, then all the equations associated with the variable are removed, and replaced by the new default equation. If the model contains an override with an @ clause, then only the equation with the matching @ clause (if any) is replaced. If a model specifies an empty @ clause, then only the default equation from the source part is overridden. Example<br>
<pre>
// In model "Bob":<br>
sgn =  1 @ x > 0<br>
sgn = -1 @ x < 0<br>
sgn = 0<br>
<br>
// In model "Sue":<br>
B = $include ("Bob")<br>
B.sgn = 1    // no "@"; replaces all 3 forms of "sgn" with single equation<br>
B.sgn = 1 @  // nothing after the "@"; replaces only sgn = 0<br>
B.sgn = 22 @ x > 0  // replaces only sgn = 1 @ x > 0<br>
</pre>

Inheritance and inclusion make the construction of large models easy. The following describes what happens when you use inheritance and inclusion to assemble parts into a model.<br>
<br>
A "population" is a set of part instances. The number of instances is specified by the reserved variable $n. (See the section "Model Layout" for details on the construction of a population.)  A model may contain several different parts, and each part may define its own $n. This implies that there may be hierarchical production of populations. That is, each instance in a population may itself contain populations of subparts. The total number of instances of a particular part is the product of its $n and the $n of each containing part. If $n is not specified, then it defaults to 1.<br>
<br>
Below is a fully-worked example of the Hodgkin-Huxley cable model. It starts by showing each source model with only their locally-defined equations. Then it expands the Hodgkin-Huxley Compartment equation set to show how inheritance and inclusion work. It concludes with the cable model and its fully expanded equation set to show how hierarchical inclusion works. Some models have brief commentary to highlight features.<br>
<br>
Passive Membrane (a kind of compartment):<br>
<pre>
V'     = (G * (V_rest - V) + I_inj) / C<br>
G      = 0.3<br>
V_rest = 10.613<br>
C      = 1<br>
</pre>

Ion Channel:<br>
<pre>
$up.V' += I / C<br>
</pre>
The special namespace $up in front of V’ forces it to reference the enclosing part. I and C are not defined here; they don’t appear on the left-hand side of an equation. Therefore they must be satisfied by the enclosing or inheriting part.<br>
<br>
Potassium Channel:<br>
<pre>
parent   = $inherit ("Ion Channel")<br>
I        = G * n^4 * (E - V)<br>
n'       = alpha_n * (1 – n) – beta_n * n<br>
alpha_n := (10 - V) / (100 * (exp ((10 - V) / 10) - 1))<br>
beta_n  := 0.125 * exp (-V / 80)<br>
G        = 36<br>
E        = -12<br>
</pre>
"parent" is a pseudo-variable. It is not actually computed at simulation time. The exact name is arbitrary, but must be unique in the equation set. In particular, each $inherit() line must have a distinct name. This supports versioning of equation sets, where an $inherit() may be revoked or replaced.<br>
<br>
When "Ion Channel" is inherited, $up is brought in verbatim. It is only resolved when this model is included as a part of another model.<br>
<br>
Sodium Channel:<br>
<pre>
parent   = $inherit ("Ion Channel")<br>
I        = G * m^3 * h * (E – V)<br>
m'       = alpha_m * (1 – m) – beta_m * m<br>
h'       = alpha_h * (1 – h) – beta_h * h<br>
alpha_m := (25 – V) / (10 * (exp ((25 – V) / 10) – 1))<br>
beta_m  := 4 * exp (- V / 18)<br>
alpha_h := 0.07 * exp (- V / 20)<br>
beta_h  := 1 / (exp ((30 – V) / 10) + 1)<br>
G        = 120<br>
E        = 115<br>
</pre>

Hodgkin-Huxley Compartment:<br>
<pre>
parent = $inherit ("Passive Membrane")<br>
K      = $include ("Potassium Channel")<br>
Na     = $include ("Sodium Channel")<br>
</pre>
"K" and "Na" are pseudo-variables but they serve a crucial role: they specify the prefix for the included part.<br>
<br>
Expanded equations for Hodgkin-Huxley Compartment: Note that variables on right-hand-side are fully qualified to show where they get resolved.<br>
<pre>
V'          = (G * (V_rest - V) + I_inj) / C<br>
G           = 0.3<br>
V_rest      = 10.613<br>
C           = 1<br>
K.$up.V'   += K.I / C<br>
K.I         = K.G * K.n^4 * (K.E - V)<br>
K.n'        = K.alpha_n * (1 – K.n) – K.beta_n * K.n<br>
K.alpha_n  := (10 - V) / (100 * (exp ((10 - V) / 10) - 1))<br>
K.beta_n   := 0.125 * exp (-V / 80)<br>
K.G         = 36<br>
K.E         = -12<br>
Na.$up.V'  += Na.I / C<br>
Na.I        = Na.G * Na.m^3 * Na.h * (Na.E – V)<br>
Na.m'       = Na.alpha_m * (1 – Na.m) – Na.beta_m * Na.m<br>
Na.h'       = Na.alpha_h * (1 – Na.h) – Na.beta_h * Na.h<br>
Na.alpha_m := (25 – V) / (10 * (exp ((25 – V) / 10) – 1))<br>
Na.beta_m  := 4 * exp (- V / 18)<br>
Na.alpha_h := 0.07 * exp (- V / 20)<br>
Na.beta_h  := 1 / (exp ((30 – V) / 10) + 1)<br>
Na.G        = 120<br>
Na.E        = 115<br>
</pre>

Hodgkin-Huxley Connection (to set up cable equations):<br>
<pre>
A     = $connect ("Hodgin-Huxley Compartment")<br>
B     = $connect ("Hodgin-Huxley Compartment")<br>
A.V' += (B.V – A.V) / R<br>
B.V' += (A.V – B.V) / R<br>
R     = 10<br>
</pre>
The $connect() lines declare that "A" and "B" are instances of other parts. The exact names are arbitrary. The key characteristic of a connection is the ability to reference other instances and modify their variables.<br>
<br>
Cable Model:<br>
<pre>
HH    = $include ("Hodgkin-Huxley Compartment")<br>
HH.$n = 3<br>
C     = $include ("Hodgkin-Huxley Connection")<br>
C.A   = HH<br>
C.B   = HH<br>
C.$p  = C.A.$index == C.B.$index - 1<br>
</pre>
A potential instance of connection C will be generated for every combination of two HH instances. The reserved variable $p determines whether that instance should actually exist. In this example, we are using $index to state that neighboring HH instances should link.<br>
<br>
Here is the fully expanded equation set for Cable Model:<br>
<pre>
HH.$n          = 3<br>
HH.V’          = (HH.G * (HH.V_rest – HH.V) + HH.I_inj) / HH.C<br>
HH.G           = 0.3<br>
HH.V_rest      = 10.613<br>
HH.C           = 1<br>
HH.K.$up.V’   += HH.K.I / HH.C<br>
HH.K.I         = HH.K.G * HH.K.n^4 * (HH.K.E – HH.V)<br>
HH.K.n’        = HH.K.alpha_n * (1 – HH.K.n) – HH.K.beta_n * HH.K.n<br>
HH.K.alpha_n  := (10 – HH.V) / (100 * (exp ((10 – HH.V) / 10) - 1))<br>
HH.K.beta_n   := 0.125 * exp (-HH.V / 80)<br>
HH.K.G         = 36<br>
HH.K.E         = -12<br>
HH.Na.$up.V’  += HH.Na.I / HH.C<br>
HH.Na.I        = HH.Na.G * HH.Na.m^3 * HH.Na.h * (HH.Na.E – HH.V)<br>
HH.Na.m’       = HH.Na.alpha_m * (1 – HH.Na.m) – HH.Na.beta_m*HH.Na.m<br>
HH.Na.h’       = HH.Na.alpha_h * (1 – HH.Na.h) – HH.Na.beta_h*HH.Na.h<br>
HH.Na.alpha_m := (25 – HH.V) / (10 * (exp ((25 – HH.V) / 10) – 1))<br>
HH.Na.beta_m  := 4 * exp (- HH.V / 18)<br>
HH.Na.alpha_h := 0.07 * exp (- HH.V / 20)<br>
HH.Na.beta_h  := 1 / (exp ((30 – HH.V) / 10) + 1)<br>
HH.Na.G        = 120<br>
HH.Na.E        = 115<br>
C.A            = HH<br>
C.B            = HH<br>
C.A.V'        += (B.V – A.V) / R<br>
C.B.V'        += (A.V – B.V) / R<br>
C.R            = 10<br>
C.$p           = C.A.$index == C.B.$index - 1<br>
</pre>

<h2>Instantiation and Simulation</h2>

This section describes a fairly specific procedure for simulation which is true mainly of the reference C backend. The purpose is to make the intended semantics clear, rather than to overly constrain how other backends behave. Simulation is on a "best effort" basis. A simulator should always try to run its closest approximation of the written model. It should provide warnings when the model contains elements that can’t be simulated according to these expectations. A simulator should only terminate with an error if the model is truly impossible to run, even in some limited form.<br>
<br>
N2A reserves some variables to have special meaning during the instantiation of parts. All reserved variables start with the dollar-sign ($). These variables never resolve up the containment hierarchy, but instead have well-defined default values.<br>
<br>
Before simulation, N2A fully expands the equation set for a model, processing all $inherit() and $include() statements.<br>
<br>
The equations of an instance are evaluated immediately when it is first created. Then a full time-step will go by before another evaluation. During the very first cycle of a simulation, parts are instantiated while $t is still 0. Thus, most instances will execute their init cycle when $t is 0, and their first non-init cycle when $t advances by $dt. During init, almost all variables are 0 except for $index and $init. In particular, $dt is always 0 because no simulation time has passed yet.<br>
<br>
The time-sequence for a simulation is:<br>
<pre>
$t = 0<br>
instantiate new parts based on $n<br>
evaluate each equation set with $init=1 and $dt=0 (no sim-time has passed yet)<br>
instantiate connections induced by new parts, and evaluate each equation set as above<br>
$t += $dt  (where $dt is amount of sim-time that has passed, always greater than 0)<br>
evaluate all current equation sets with $init=0<br>
instantiate any new compartments and connections with $init=1, $dt=0, $t>0<br>
$t += $dt …<br>
</pre>

The procedure for generating new instances in a population is:<br>
<pre>
For i = (previous value of $n) to (new value of $n-1)<br>
Create a new instance of the part<br>
Set all variables and implicit integrands to zero<br>
Assign $index from pool of available numbers, else set $index = i<br>
Set $init = 1<br>
Evaluate $ equations<br>
Evaluate non-$ equations<br>
Set $init = 0<br>
</pre>

Most equation sets will assign a value to $xyz, giving the new instance a location in space. When $variables are evaluated at init time, only $index and $init are defined. If any initialization depends on the results of other initializations, then it is necessary to organize your equation set to use temporaries. Such temporary variables should not be prefixed with $.<br>
<br>
At init time there is an exception to the instantaneous evaluation rule. $variables are evaluated first, then their values are made available to the non-$ equations. Furthermore, for connections, $xyz is explicitly evaluated for spatial filtering, so it is available when $p is evaluated.<br>
<br>
The procedure for creating connections is:<br>
<br>
Select an arbitrary population to iterate over in the outer loop. (Call its instances “A”.)<br>
<pre>
For each newly created A in “from” population<br>
Filter subset of “to” population (criteria ANDed together):<br>
Select $k nearest parts<br>
Select parts within $radius of projected position<br>
Permute the subset, such that each A is paired with a different ordering<br>
For each B in subset<br>
If (connections of this type to A) >= A.$max, then stop iterating<br>
If (connections of this type to B) >= B.$max, then skip to next B<br>
if $p > random draw with uniform distribution in [0,1)<br>
Create new instance of connection<br>
For each old A in the “from” population<br>
Do same as above, but only interact with newly created B in other population<br>
</pre>

Parts of the above procedure repeat as necessary until every A has connections >= A.$min and every B has connections >= B.$min. However, it is possible to specify a network where all members of one population reach their $max before all members of the other reach their $min. In this case, the simulation will continue with $min unfulfilled.<br>
<br>
Sometimes a population connects to itself. This raises the question of whether an individual instance can connect to itself, or only to its neighbors. To test whether both ends of a connection are the same instance, compare their aliases. For example:<br>
<pre>
$p = A != B  // only true if A and B refer to different instances<br>
</pre>