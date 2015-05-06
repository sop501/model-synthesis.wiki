[EMFtoCSP: A Tool for the Lightweight Verification of EMF Models](https://hal.inria.fr/hal-00688039/document)
this approach generates an instance of a model by translating the model and its constraints into a constraint satisfaction problem(CSP). a CSP is a tuple <V,D,C> where V is the set of variables, D is the (finite) set of domains for each variable and C is the set of constraints that stipulates the relationship among the variables. CSP are solved by assigning values to variables that satisfies the constraints.inheritance, containment reference, etc are some ways by which constarints may be defined.



[A CSP Approach for Metamodel Instantiation](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6735367)
model generation is useful for testing and designing a metamodel(if models are well captured). a model generation technnique should be scalable, valid( conform to the metamodel and enforce constraints0, flexible and adequately cover the metamodel. this paper uses a CSP approach to generate models that satisfy the four properties. variables are used to model the instances of each class and features of each instance. each variables has a set of domains that are disjoint for each distinct classes. an instance of a class model,a , references an instance of class model b, by being assigned the value of b. the constraints are modelled by either limiting the domain of the relevant class instance or making sure values of referenced classes are equal.



[Generating Models Using Metaheuristic Search](https://york.academia.edu/Departments/Computer_Science/Documents?page=6)
this paper tries to generate models using a search based approach. to do this we would need a representation of the set of solutions and a fitness function to determine how good each potential solution is. the set of soultions is created by exploiting the containment properties of the metamodel and the fitness function is designed based on the properties we want the models to exhibit e.g randomness, uniqueness, etc. adequate constraint satisfaction setting of attribute values, cross model referencing are not yet supported in the paper.


[Randomized Model Generation for Performance Testing of Model Transformations](http://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=6899195)
this paper aims to generate models that are valid, efficient, random and easy to configure. a metamodel is formally defined as M = (T, H, A, R, C, assoc, mult, ≺), where
T= set of classes where each represents a type of elements
H= set of abstract classes and H<=T
A= set of attributes that maps each class t ∈ T to a primitive data type
R= set of references which shows the relationship among the elements
C= set of containment references and C <= R
assoc= function that maps each r E R to a pair of (t,s) ∈ T
mult = multiplicity function for each reference
≺ = show the hierachy among the classes.

the model to be generated is defined as M = (N, E, typeN , typeE) where
N = set of elements
E = set of references
typeN = function mapping n ∈ N to its type T in the metamodel
typeE = function mapping e ∈ E to its type R in the metamodel

the generation is done in four phase. user defined configuration, element and attribute generation, reference generation and validation due to the constraints that can't be solved during the model generation. the algorithms for each phase is given and the complexity is shown to be polynomial. the models generated also conforms to a range on constraints as long as there is no conflict among them

