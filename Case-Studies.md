### Table of Contents

* [Subset Sum](#subset-sum)
* [Pulse Generator](#pulse-generator)
* [Simulation of Kernel P Systems Using FLAME](#simulation-of-kernel-p-systems-using-flame)
* [Modelling and validating a cruise control system for an electric bike](#modelling-and-validating-a-cruise-control-system-for-an-electric-bike)
* [Spiking Neural P Systems Simulation and Verification](#spiking-neural-p-systems-simulation-and-verification)



## Subset Sum

The Subset Sum problem is known as the following problem: a set of integers and an integer s, does any non-empty subset sum to s?  It is formally stated as follows: Given a finite set A = {a1,...,an}, of n elements, where each element ai has an associated weight, wi, and a constant k ∈ N, it is requested to determine whether or not there exists a subset B ⊆ A such that w(B) = k, where w(B) = ∑ai∈Bwi.

Download the kPLingua model [here](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/subsetSumModel.kpl), and some example properties to be verified [here](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/subsetSumQueries.kpq) in kP-Query specification. 



## Pulse Generator

The Pulse Generator is a synthetic biology system. It is composed of two types of bacterial strains: sender and pulsing cells (see the figure below). The sender cells produce a signal (3OC6-HSL) and propagates it through the pulsing cells, which express the green fluorescent protein (GFP) upon sensing the signal. The excess of the signalling molecules are propagated to the neighbouring cells.

![Pulse Generator](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/pulseGeneratorCells.png)

Sender cells synthesize the signalling molecule 3OC6-HSL (AHL) through the enzyme LuxI, expressed under the constitutive expression of the promoter PLtetO1. Pulsing cells express GFP under the regulation of the PluxPR promoter, activated by the LuxR_3OC6_2 complex. The LuxR protein is expressed under the control of the PluxL promoter. The GFP production is repressed by the transcription factor CI, codified under the regulation of the promoter PluxR that is activated upon binding of the transcription factor LuxR_3OC6_2. 

Download the kPLingua model for 1 sender, 10 pulsing cells [here](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/PulseGenerator.kpl), while the kP-Queries file containing a series of successfully verified properties can be found [here](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/PulseGenerator.kpq).



## Simulation of Kernel P Systems Using FLAME

In the paper [Agent-Based Simulation of Kernel P Systems with Division Rules Using FLAME](https://doi.org/10.1007/978-3-319-54072-6_18) the Subset sum problem was considered in a comparative case study between kPWorkbench models simulation and their FLAME counterparts.

For more details, you can download:  

- The [archive](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/KPL_files.zip) with the kP-Lingua models for Subset sum problem.

- The [Flame models](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/FLAME_models.zip) used for simulation, automatically generated using the kPWorkbench translator module here

- The [kPWorkbench tool](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/kpw.7z) used for simulation and its user interface [kPUI](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/KpUi.7z). 



## Modelling and validating a cruise control system for an electric bike

In the paper [Modelling and Validating an Engineering Application in Kernel P Systems](https://doi.org/10.1007/978-3-319-73359-3_12), a kernel P system model was designed and used for modelling and validating a cruise control system for an electric bike. For more details you can download an [archive](https://github.com/Kernel-P-Systems/kPWorkbench/blob/master/_wiki/ebike.zip) with the kP-Lingua model, kP-Query file, the NuSMV translation and result of the verification. 

## Spiking Neural P Systems Simulation and Verification 

Spiking Neural P Systems (SN P systems, for short) are a particular class of P Systems abstracting ideas from neurobiology.
In a recently submitted paper, we present a methodology that maps some classes of SN P systems to equivalent kernel
P systems, which allows analysing SN P systems dynamics using the kPWORKBENCH tool.  We illustrate the applicability of our
approach in some case studies, including an example system from synthetic biology.  For more details you can see the experiment files [here](https://github.com/Kernel-P-Systems/kPWorkbench/tree/master/resources/BICAS2020) or directly download an [archive](https://github.com/Kernel-P-Systems/kPWorkbench/raw/master/resources/BICAS2020/BICAS_2020.zip) with the corresponding kP-Lingua models, the NuSMV translation files and the result of the properties verification. 