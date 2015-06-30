**SEMI-AUTOMATED TEST MODEL GENERATION**

**Introduction**   
Model driven engineering (MDE) makes use of models as first class artefacts for software development. The structures of these models vary depending on their intended usage and properties. These structures are described by metamodels and sometimes further external constraints might be imposed on the models in order for the models to exhibit other desired characteristics not covered by the metamodels. The models are also manipulated by Automated model management programs like model to model transformation, model validation, model composition, etc . However since these are programs they can have bugs and they therefore need to be tested. In order to test them we will need test data that are valid, i.e models that conforms to the metamodel and satisfy constraints. Unfortunately, the application of MDE to larger and more complex systems makes the structure of the metamodels complex and harder constraints are needed in order to satisfy the intended purpose. The use of manual method for generation of these test models is error prone, time and labour consuming, hence there is need to automate the generation process.

**Existing Approaches**   
Some studies have been carried out towards automating the generation of test models. We can extract four main approaches from the literature. We compare these approach against the following criteria as stated in[1][2]    
•  Valid: Able to generate models that conforms to the metamodel and satisfies the constraint   
•  Repeatable: able to reproduce exactly the same models over and over again y using a given seed   
•  Flexible: Able to be generate different test models that exhibit different characteristics in an efficient way   
•  Scalable: able to generate huge number of models    
•  Adequate metamodel coverage: the model generated should be a good representation of the metamodel

1)   Constraints approach. [3][4][5][6] In this approach, the metamodel and constraints are transformed into constraint satisfaction problem (CSP) or satisfiable modulo theories (SMT). These problems are then solved using a CSP or SMT solver and the resulting solution, are transformed back into valid instances of the metamodel. This approach is valid, flexible but inefficient, poor metamodel coverage and not repeatable.   
2)   Model fragmentation [7]: in this approach, a partial model known as model fragment is manually created and the rest is the automatically generated from the partial model. The reason is that most of the times, there are specific properties the user is interested in when generating a model, however these properties have some other dependencies that must be satisfied in order to produce a valid model. The user the focus on the objects of interest i.e the model fragments, and the rest are then automatically generated. This approach is flexible, but inefficient, cannot handle constraints, has poor metamodel coverage, not repeatable and requires high human intervention for the supply of model fragments    
3)   Configuration approach[8][9]: in this approach, the metamodel is transformed into a configuration model e.g graph with some rules which are determined by patterns in the metamodel. These rules are used to guide the generation process. Relationships are then assigned to the instances generated. This approach efficient, but may produce invalid models. It is also inflexible and not repeatable    
4)   Tree Specification [2]: the metamodel is represented as trees b exploiting the hierarchical and acyclic properties in the metamodel. Large random trees corresponding to the tree specifications are then generated using Boltzman algorithm. These trees are then transformed back as instances of the metamodel. This approach efficient, but may produce invalid models. It is also inflexible and not repeatable
 
**Existing Tools**    
In this section I tried to review existing tools that based on different approaches listed above. 9 tools were chosen however only four were available at the time of writing this proposal. The four tools were then tested against a complex metamodel, the Ecore meta-model itself (Ecore.ecore), which is the object-oriented metamodeling language of the eclipse modelling framework (EMF) and has become the de-facto standard in model driven engineering. However none of the tools was able to generate an instance of the metamodel because not all of its features is supported.  A simplified version of the metamodel was then created and tested against a complex constraint: the “Eugenia” constraints[10]. Eugenia[11] is a model to model transformation tool that transforms a model in EMF into a graphical model in the graphical modelling framework (GMF). However some constraints has to be enforced on the EMF model for a smooth transformation. These set of constraints are what is referred to as Eugenia constraints.    
The table below gives summary of my findings.

% !TEX program = xelatex
\begin{center}
\begin{tabular}{ |c|c|c|c| } 
 \hline
 Tools & Avg Time(without constraints) & output with constraints & reason \\ 
 Grimm[2] &250ms &Error: constraints is unsatisfiable  & does not support ocl function exists and names assignment \\ 
 EMFtoCSP & 200ms&out of search space & constraints too complex \\ 
RMG & 200ms&constraints cannot be translated to rmg specification & rmg is limited with graphical addition of constraints \\
 \hline
\end{tabular}
\end{center}
TABLE TO BE ADDED SOON


It can be seen clearly that existing tools fails when a complex set of constraints is imposed on the metamodel. Assignment of values (e.g. “gmf.diagram” in Eugenia constraints) were also not considered in the constraints satisfaction. Furthermore none of these tools are repeatable and this is very important in order to reproduce a testing scenario since it is almost likely that changes would occur to the generated models during testing.

**Research Objectives**    
The objective of this research is to come up with an approach of generating test models that satisfy the following properties    
•  Valid/ invalid: the generated models should conform to the metamodel and satisfy complex constraints. The approach should also be able to generate invalid models when specified by the user e.g for model validation testing    
•  Repeatable: since the models are to be used for testing, there is probability that the models would be changed during testing. However there may be need to reproduce the testing process using the same test models, hence our process should guarantee repeatability     
•  Flexible: Our approach should be flexible and easy to configure for different testing scenarios.

**Proposed Approach**    
Since most automatic generation process could not deal with complex constraints. I would like to propose a framework that uses a semi-automated approach towards generating models that exhibit the above characteristics. This framework is to be built on the existing epsilon framework[12] to produce valid metamodels that are repeatable, valid and flexible. Epsilon is a platform for building consistent interoperable family of languages and tools for different model management operations such as code generation, model refactoring, model to model transformation, model validation and so on.  Its basic language is the epsilon object language (EOL)[13] which is flexible and easily extensible. For each generation process, a seed is automatically generated, if not supplied by the user, in order to enforce repeatability.  The figure below gives an overview of the proposed approach.
![Fig 1.0: proposed approach](https://cloud.githubusercontent.com/assets/11440340/8407586/1256dc96-1e60-11e5-85ee-1f418735992a.png)

**Summary**     
The aim of this research is to be able to generate valid, flexible and repeatable test models that can satisfy simple and complex constraints efficiently. It is hoped that on completion our framework would be able to enforce simple constraints efficiently compared to existing tools and also satisfy the complex constraints which cannot be handled by the existing tools.


References    
[1]	A. Ferdjoukh, A.-E. Baert, A. Chateau, R. Coletta, and C. Nebut, “A CSP Approach for Metamodel Instantiation,” in 2013 IEEE 25th International Conference on Tools with Artificial Intelligence (ICTAI), 2013, pp. 1044–1051.    
[2]	A. Mougenot, A. Darrasse, X. Blanc, and M. Soria, “Uniform Random Generation of Huge Metamodel Instances,” in Model Driven Architecture - Foundations and Applications, R. F. Paige, A. Hartman, and A. Rensink, Eds. Springer Berlin Heidelberg, 2009, pp. 130–145.    
[3]	S. Sen, B. Baudry, and J.-M. Mottu, “Automatic Model Generation Strategies for Model Transformation Testing,” in Theory and Practice of Model Transformations, R. F. Paige, Ed. Springer Berlin Heidelberg, 2009, pp. 148–164.     
[4]	C. A. Gonzalez, F. Buttner, R. Clariso, and J. Cabot, “EMFtoCSP: A tool for the lightweight verification of EMF models,” in Software Engineering: Rigorous and Agile Approaches (FormSERA), 2012 Formal Methods in, 2012, pp. 44–50.    
[5]	C. Fiorentini, A. Momigliano, M. Ornaghi, and I. Poernomo, “A Constructive Approach to Testing Model Transformations,” in Theory and Practice of Model Transformations, L. Tratt and M. Gogolla, Eds. Springer Berlin Heidelberg, 2010, pp. 77–92.    
[6]	S. Ali, M. Z. Iqbal, A. Arcuri, and L. Briand, “A Search-Based OCL Constraint Solver for Model-Based Test Data Generation,” in 2011 11th International Conference on Quality Software (QSIC), 2011, pp. 41–50.    
[7]	E. Brottier, F. Fleurey, J. Steel, B. Baudry, and Y. le Traon, “Metamodel-based Test Generation for Model Transformations: an Algorithm and a Tool,” in 17th International Symposium on Software Reliability Engineering, 2006. ISSRE ’06, 2006, pp. 85–94.    
[8]	K. Ehrig, J. M. Küster, and G. Taentzer, “Generating instance models from meta models,” Softw. Syst. Model., vol. 8, no. 4, pp. 479–500, Jul. 2008.    
[9]	H. Xiao, Z. Tian, M. Zhiyi, and S. Weizhong, “Randomized Model Generation for Performance Testing of Model Transformations,” in Computer Software and Applications Conference (COMPSAC), 2014 IEEE 38th Annual, 2014, pp. 11–20.    
[10] https://git.eclipse.org/c/epsilon/org.eclipse.epsilon.git/plain/plugins/org.eclipse.epsilon.eugenia/transformations/ECore2GMF.evl    
[11]	D. S. Kolovos, L. M. Rose, S. B. Abid, R. F. Paige, F. A. C. Polack, and G. Botterweck, “Taming EMF and GMF Using Model Transformation,” in Model Driven Engineering Languages and Systems, D. C. Petriu, N. Rouquette, and Ø. Haugen, Eds. Springer Berlin Heidelberg, 2010, pp. 211–225.    
[12]	K. Dimitris, R. Louis, G.-D. Antonio, and P. Richard, The Epsilon Book.    
[13]	R. F. Paige, D. S. Kolovos, L. M. Rose, N. Drivalos, and F. A. C. Polack, “The Design of a Conceptual Framework and Technical Infrastructure for Model Management Language Engineering,” in Proceedings of the 2009 14th IEEE International Conference on Engineering of Complex Computer Systems, Washington, DC, USA, 2009, pp. 162–171.

