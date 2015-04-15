[Automatic Model Generation Strategies for Model Transformation Testing](http://www.irisa.fr/triskell/publis/2009/Sen09a.pdf)
Automatic Model Generation Strategies for Model Transformation Testing
Sagar Sen1, Benoit Baudry1, and Jean-Marie Mottu1
INRIA, Centre Rennes - Bretagne Atlantique, Campus universitaire de beaulieu, Rennes Cedex
in mutation analysis we develop a set of mutants or error operation and the compare its output with the correct program. when the output of the correct program and mutant program is different, we say the mutant is killed.


[A white Box Test generation Approach for ATL Transformations](https://hal.inria.fr/hal-00711819/file/atltest.pdf)
ATLTest: A White-Box Test Generation Approach for ATL Transformations
Carlos A. Gonz´alez and Jordi Cabot
Ecole des Mines de Nantes - INRIA - LINA, Nantes, (France)

it basically consists of three steps.first we analyse the ATL transformation and generate a dependency graphgraph(like the control flow graphs) which are the condition that should be met. then we traverse the graph a number of times i.e assign truth values to the constraints and finally test cases that conform to the source meta-model and satisfy the test constraints are created.
the dependency graph is created as two ordered sets of nodes and arcs in the order they are created. consider for example a transformation rule for studentModules to recordTranscript(in the MDE exercises). a transcript will only be created if a student takes a module and he has a grade in it. so to check if a student takes a module would be a node and check if he has a grade would also be a node. A student can also not have a grade in a course he did not take,therefore there will be interrelation and the arcs is used to show this.
each traversal of the dependency graph generates a set of constraints that a new test case must adhere to. the whole process is controlled by "coverage criteria". in the example,at each traversal, a different truth value or set of truth values is assigned to each OCL expression at each node which implies that After “n” traversals, “n” sets of constraints to characterize “n” test cases will have been obtained.
this approach focus more on the internal structure of the model transformation being considered in order to make the test case generation effective.


[Uniform random generation of huge metamodel instances](http://www.labri.fr/perso/xblanc/data/papers/ECMDA09.pdf)
Uniform random generation of huge metamodel instances
Alix Mougenot, Alexis Darrasse, Xavier Blanc, and Mich`ele Soria

this approach transforms the metamodel into tree specifications and then Boltzmann method to randomly generate large trees corresponding to the tree specifications.  this approach is scalable and produces large uniform models. a major limitation is that not all metamodels can be expressed as tree specifications e.g non-containment references, therefore this kind of models cannot be generated.
the containment relationship between elements of a metamodel makes it possible to generate a tree specification since they are  hierachical and acyclic.