# UM-Bridge Workshop 2026

![UM-Bridge logo](/UM-Bridge-logo.png)

UM-Bridge is a language-agnostic interface linking Uncertainty Quantification (UQ) packages and numerical model software. It allows

* Speeding up UQ projects from prototype to HPC
* Making UQ and model software available to a wide audience
* Reproducible, community-driven UQ benchmarking

For more information, see [UM-Bridge documentation](https://um-bridge-benchmarks.readthedocs.io/en/docs/).

This workshop has the following goals:

* Get users familiar with UM-Bridge
* Initiate collaborations between UQ and model experts
* Advance the UQ software ecosystem

## Organizers

* Anne Reinarz [anne.k.reinarz@durham.ac.uk](mailto:anne.k.reinarz@durham.ac.uk)
* Chung Ming Loi [chung.m.loi@durham.ac.uk](chung.m.loi@durham.ac.uk)

## Time and Location

The workshop will be held online and span two half days:
* Monday, December 7 2026, 13:00 - 17:00 CET
* Tuesday, December 8 2026, 13:00 - 17:00 CET

## Registration

Registration is available through the [registration form](https://forms.gle/Xm4GZDuPttLW1Psf8).

## Prerequisites

For practical exercises, you will need working installations of
* docker (available at [docker.com](https://www.docker.com/))
* Python

## Schedule
Monday, 7 December 2026

| Time  | Session                                                                                       |
| ----- | --------------------------------------------------------------------------------------------- |
| 13:00 | Welcome                                                                                       |
| 13:05 | Anne Reinarz (Durham University): Introduction to UM-Bridge                                   |
| 13:40 | Dmitry Nikolaenko (Durham University): Practical session on UM-Bridge basics / Participants' projects                                          |
| 14:20 | Anne Reinarz : Intro containers, containerized UM-Bridge models/benchmarks                             |
| 14:40 | Dmitry Nikolaenko (Durham University): Practical session on Containerized models / Participants' projects                                      |
| 15:00 | Coffee break                                                                                  |
| 15:30 | Andrea Morini, Technical University of Braunschweig                                           |
|       | Title: StatFEMEUCLID.jl: Data assimilation and model discovery supported by UMBridge.jl       |
| 15:45 | ~~Rui Carvalho, Durham University~~ Cancelled                                                               |       
|       | ~~Title: Fast and Principled Equation Discovery from Chaos to Climate~~                           |       
| 16:00 | Alice Gabriel, UC San Diego                                                                   |
|       | Title: Uncertainty quantification for earthquake dynamic rupture simulations with SeisSol     |
| 16:30 | Laura Scarabosio, Radboud University and Juliette Dubois, TU Berlin                            |
|       | Title: High-Dimensional Bayesian Level Set Inversion in Time-Domain Acoustic Waves with UM-Bridge |
| 17:00 | Wrap up                                                                                       |


Tuesday, 8 December 2026

| Time  | Session                                                                 |
| ----- | ----------------------------------------------------------------------- |
| 13:00 | Chung Ming Loi (Durham University): UM-Bridge models in the cloud and on classical HPC               |
| 13:30 | Dmitry Nikolaenko (Durham University): Practical session on UM-Bridge cloud + HPC / Participants' projects        |
| 14:00 | Short break / discussion                                                |
| 14:30 | Lightning talks                                                           |
|       | Andrés Miniguano-Trujillo (King’s College London)                                               |
|       | Kseniia Kurishchenko (Barcelona Supercomputing Center)                                                    |
|       | Stefania Colombo (Politecnico di Milano)                                                       |
|       | Linus Seelinger (Pasteur Labs)                                           |
|       | Joseph Muré (EDF)                                                       |
|       | Tamadur Albaraghtheh (Helmholtz-Zentrum Hereon)                        |
|       | Upasana Roy (University of Missouri-Columbia)                          |
|       | Henri Gerigk (University of Oldenburg)                          |
|       | Tung Le (University of Oldenburg)                                |
| 15:00 | Coffee break                                                  |
| 15:30 | Mario Wille, Technical University of Munich                                            |
|       | Title: High-Order ADER-DG on GPUs for Uncertainty Quantification of Landslide Tsunamis with ExaHyPE and UM-Bridge         |
| 16:00 | Chung Ming Loi, Durham University                                            |
|       | Title: Learning Noise from Plasma Simulation with a Heteroscedastic Gaussian Process                             |
| 16:15 | Short break                                                          |
| 16:30 | Pavel Lipskiy, Durham University                       |
|       | Title: Faster Analytic Hessians in Roofit                                      |
| 16:45 | Closing Remarks / Wrap-up                                               |

## Abstracts

- **Speaker: Andrea Morini**

   Title: StatFEMEUCLID.jl: Data assimilation and model discovery supported by UMBridge.jl

   Abstract: A recent publication in the solid mechanics community provides an algorithm which combines a Bayesian based assimilation technique (statFEM) with an unsupervised calibration-discovery method (EUCLID), which aims to provide a reliable prognosis in the context of sparse and noisy displacement measurements. 
The method showed promising results for synthetic data so that it was decided to provide a software package, StatFEMEUCLID.jl, that can be integrated in the existing framework concerning either the uncertainty quantification or the model calibration topic. 
StatFEM-EUCLID relies on the solution of a finite element model and therefore requires an interface with a FE solver. Given the wide variety of solvers available in the computational mechanics community, including in-house implementations developed by individual research groups, we designed the StatFEMEUCLID.jl package around UM-Bridge. This choice promotes reproducibility and flexibility from the user to the choice the FE solver is more comfortable with.

- ~~**Speaker: Rui Carvalho**~~ Cancelled

   ~~Title: Fast and Principled Equation Discovery from Chaos to Climate~~

   ~~Abstract: Our ability to predict, control and understand complex systems rests on discovering their governing equations. Existing methods for identifying them from noisy and limited observations force a compromise between automation, statistical rigor and computational efficiency. Here we develop Bayesian-ARGOS, which combines rapid frequentist screening of a large candidate library with Bayesian inference on the terms retained, enabling automated equation discovery with principled uncertainty quantification, conditional on the screened candidate library, at a fraction of the computational cost of existing methods. On seven chaotic systems, Bayesian-ARGOS recovers the equations more reliably than two established methods in most cases, and its diagnostics explain why more data or less noise can lower the success rate. Integrated with representation learning, it identifies the latent dynamics of global sea-surface temperature, consistently recovers the annual cycle and shows that the uncertainty usually leaves undecided whether the slow variation grows or decays. Bayesian-ARGOS opens automated, uncertainty-aware equation discovery to climate science and other fields seeking mechanistic understanding.~~

- **Speaker: Alice Gabriel**

   Title: Uncertainty quantification for earthquake dynamic rupture simulations with SeisSol

   Abstract: Physics-based dynamic rupture simulations couple fault friction, earthquake source processes and seismic wave propagation, but their inputs (fault stresses, friction parameters, subsurface structure) are poorly constrained. I will show how we combine the open-source software SeisSol, running on supercomputers, with UM-Bridge for uncertainty quantification of earthquake rupture models, and discuss other UQ applications in our group that do not (yet) use UM-Bridge, with lessons learned for coupling large HPC codes to UQ workflows.

- **Speakers: Laura Scarabosio, Juliette Dubois**

   Title: High-Dimensional Bayesian Level Set Inversion in Time-Domain Acoustic Waves with UM-Bridge

   Abstract: Reconstructing the velocity of seabed displacement from indirect measurements is a central
task in early tsunami detection. Pressure measurements in the ocean provide a promising
approach that can complement seismic data. We formulate this problem as a high-dimensional Bayesian inverse problem and discuss its implementation using UM-Bridge.

   We introduce a statistical and physical model in which the seabed velocity is represented
through a level set prior, entering as a boundary condition in a time-domain acoustic
wave equation. To mitigate the effect of phase shifts in the pressure time series data, we employ a Wasserstein log-likelihood. 

   We then discuss sampling from the posterior, where the forward DG solver and a Markov Chain Monte Carlo algorithm communicate via UM-Bridge. We will conclude with some numerical results demonstrating the feasibility of the approach, as well as the impact of wave propagation physics and likelihood hyperparameters on the reconstruction. 

- **Speaker: Mario Wille**
  
  Title: High-Order ADER-DG on GPUs for Uncertainty Quantification of Landslide Tsunamis with ExaHyPE and UM-Bridge

  Abstract: Landslide-generated tsunamis are hard to predict because their impact depends on uncertain slide parameters such as volume, friction and rheology. Quantifying these uncertainties requires many runs of expensive, high-resolution simulations. ExaHyPE is an open-source engine that solves hyperbolic PDEs with arbitrary high-order derivative (ADER) discontinuous Galerkin methods and a posteriori finite volume subcell limiting. It runs on GPUs from all major vendors on supercomputers. We have already coupled ExaHyPE tsunami models to UQ methods through UM-Bridge for a multilevel Bayesian inversion of an earthquake source. Our goal is now to extend this workflow from earthquake-generated tsunamis to landslide-generated tsunamis. With ExaSkred, built on ExaHyPE, we simulate the landslide together with the tsunami it generates on adaptive grids entirely on GPUs and present our first steps towards UQ for these coupled simulations.

- **Speaker: Chung Ming Loi**

  Title: Learning Noise from Plasma Simulation with a Heteroscedastic Gaussian Process

  Abstract: Computer simulations solve differential equations that describe physical phenomena and are often treated as noiseless ground truths for downstream tasks such as surrogate modelling and machine learning. In this talk, we consider ill-behaved systems, where the output varies non-smoothly with its inputs. A prominent example is turbulent transport in plasma simulations driven by unstable eigenmodes. These micro-instabilities are one of the dominant heat transport mechanisms that determine operational behaviour in a fusion reactor. But they are computationally expensive to simulate and difficult to predict, making the parameter space exploration challenging. We model these irregularities as diagonals of a kernel matrix using a heteroscedastic Gaussian process, and present early results demonstrating its potential both as an anomaly detector and as a way to improve regression performance.

- **Speaker: Pavel Lipskiy**

  Title: Faster Analytic Hessians in Roofit

  Abstract: Nearly every statistical result in high-energy physics ends with a likelihood minimization. The ROOT framework is used for processing petabytes of Large Hadron Collider Data. Within it, the RooFit library is responsible for building likelihoods and Minuit2 minimizes it. Traditionally this uses numerical derivatives. More recently, RooFit generates a self-contained C++ representation of the likelihood and differentiates it at runtime with Clad, a Clang/LLVM source-transformation AD plugin.

  Clad's Hessian support promises an exact second-derivative matrix at O(N) rather than O(N²) evaluations. However, the performance of it is still behind numeric methods. This talk explores how Clad computes Hessians, and how their performance can be improved. 

