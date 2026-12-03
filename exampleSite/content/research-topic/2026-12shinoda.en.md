---
title: "Simulating Large-Scale Biomolecules: GENESIS-SPICA for Advanced Molecular Dynamics"
date: 2026-12-03T00:00:00+09:00
draft: true
bg_image: "images/backgrounds/page-title.jpg"
description: "We implemented the SPICA coarse-grained model in the GENESIS software to enable high-efficiency simulations of large-scale biomolecular systems."
image: "images/backgrounds/page-title.jpg"
rt_categories: ["Physical Chemistry"]
rt_tags: ["Physical Chemistry", "Theoretical Chemistry", "Molecular Simulation", "Biomolecules", "Coarse-Grained Models"]
author: "shinoda"
type: "research-topic"
---

### Exploring Life's Machinery with Supercomputers

Inside our bodies, complex assemblies of biomolecules such as proteins and lipids work together to sustain life. Molecular simulations, which replicate the motions of these molecules on computers, have become essential tools for drug discovery and life science research. However, simulating every single atom in detail requires immense computational power, making it difficult to study massive structures like viral particles or long-time biological processes.

### Streamlining Calculations with Coarse-Grained Models

To overcome this limitation, researchers use "coarse-grained (CG) models." By grouping multiple atoms together into single interaction sites, these models significantly reduce the degrees of freedom and enable simulations of large biological assemblies over extended time scales.
In this work, we successfully integrated the SPICA CG force field—widely used for lipid membranes and other systems—and its polar water variant (pSPICA) into the high-performance molecular simulation software GENESIS. This implementation accurately reproduces results from established packages while combining the physical accuracy of SPICA with the exceptional parallel efficiency of GENESIS.

### Achieving High Performance and Scale

Furthermore, we demonstrated that multiple time-step (MTS) integration substantially improves computational performance compared with conventional single time-step schemes. Benchmark simulations of lipid bilayers and protein assemblies confirmed stable and robust performance across diverse and complex biomolecular systems.

### Opening New Horizons in Theoretical Chemistry

By combining the parallel efficiency of GENESIS with the physical accuracy of SPICA, GENESIS-SPICA enables simulations of large-scale biological phenomena—such as viral particles and membrane fusion processes—at previously inaccessible temporal and spatial scales. Theoretical chemistry continues to push the boundaries of what we can observe and understand in the molecular world.

### References
- Jaewoon Jung, Ryo Urano, Yangyang Zhang, Yusuke Miyazaki, Wataru Shinoda, Yuji Sugita (2026) "Implementation of SPICA/pSPICA Coarse-Grained Models in GENESIS for Large-Scale Molecular Dynamics Simulations" Journal of Chemical Theory and Computation. [DOI: 10.1021/acs.jctc.6c01657](https://doi.org/10.1021/acs.jctc.6c01657)

Learn more about [**Prof. Shinoda**](/en/faculty/shinoda) → [**Theoretical and Computational Chemistry Laboratory**](/en/laboratory/theocomp/)
