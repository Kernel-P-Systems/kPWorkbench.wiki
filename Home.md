## Table of Contents
* [Case Studies](https://github.com/Kernel-P-Systems/kPWorkbench/wiki/Case-Studies)
* [People](https://github.com/Kernel-P-Systems/kPWorkbench/wiki/People)
* [Publications](https://github.com/Kernel-P-Systems/kPWorkbench/wiki/Publications)



![kPWorkbench](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/logo.png)

**kPWorkbench** is a software framework, developed to support the computational analysis of **kernel P systems**. The framework integrates a set of tools and translators that bridge several target specifications employed for kP system models, written in **kP-Lingua**. kPWorkbench permits _simulation _and _formal verification_ of kP system models using several simulation and verification methodologies and tools.

The framework features a native simulator, **kPWorkbench Simulator**, allowing the simulation of kP system models. In addition, it also integrates the **FLAME Simulator**, a general purpose large scale agent based simulation environment, based on a method that allows to express kP systems as a set of communicating X-machines.

kPWorkbench’s model checking environment permits the formal verification of kernel P system models. The framework supports both _Linear Temporal Logic (LTL)_ and _Computation Tree Logic (CTL)_ properties by making use of the **SPIN** and **NUSMV** model checkers. A property language is defined - **kP Queries**, comprising a list of natural language statements representing formal property patterns, from which the formal syntax of the SPIN and NUSMV formulas are automatically generated.