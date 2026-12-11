================================================================================
GROMACS INPUT FILES FOR SORTASE A–MACROCYCLIC PEPTIDE MD SIMULATIONS
================================================================================

Repository title:
Molecular Dynamics Input Files for De Novo Macrocyclic Peptide–Sortase A
Complexes

--------------------------------------------------------------------------------
1. OVERVIEW
--------------------------------------------------------------------------------

This repository contains the starting coordinate files, molecular topologies,
position-restraint files, and GROMACS run-parameter files used for all-atom
molecular dynamics (MD) simulations of three de novo macrocyclic peptide
binder candidates in complex with Staphylococcus aureus Sortase A (SrtA):

    SMP01
    SMP41
    SMP103

The files are provided to facilitate reproducibility of the molecular dynamics
simulation setup and to allow direct inspection of the molecular topology of
each peptide–protein complex.

Each system is stored in a separate directory and contains the corresponding
starting structures, GROMACS topology files, and simulation parameter files.


--------------------------------------------------------------------------------
2. DIRECTORY STRUCTURE (SrtA_macrocyclic_peptide_MD_inputs.zip)
--------------------------------------------------------------------------------

SrtA_macrocyclic_peptide_MD_inputs/
|
|-- charmm36-jul2021.ff/
|   |-- [CHARMM36 force-field files and subdirectories]
|
|-- SMP01/
|   |-- SMP01.pdb
|   |-- SMP01_processed.gro
|   |-- SMP01_solv_ions.gro
|   |-- topol.top
|   |-- topol_Protein_chain_A.itp
|   |-- topol_Protein_chain_B.itp
|   |-- posre_Protein_chain_A.itp
|   |-- posre_Protein_chain_B.itp
|   |-- minim.mdp
|   |-- ions.mdp
|   |-- nvt.mdp
|   |-- npt.mdp
|   `-- md.mdp
|
|-- SMP41/
|   |-- SMP41.pdb
|   |-- SMP41_processed.gro
|   |-- SMP41_solv_ions.gro
|   |-- topol.top
|   |-- topol_Protein_chain_A.itp
|   |-- topol_Protein_chain_B.itp
|   |-- posre_Protein_chain_A.itp
|   |-- posre_Protein_chain_B.itp
|   |-- minim.mdp
|   |-- ions.mdp
|   |-- nvt.mdp
|   |-- npt.mdp
|   `-- md.mdp
|
`-- SMP103/
    |-- SMP103.pdb
    |-- SMP103_processed.gro
    |-- SMP103_solv_ions.gro
    |-- topol.top
    |-- topol_Protein_chain_A.itp
    |-- topol_Protein_chain_B.itp
    |-- posre_Protein_chain_A.itp
    |-- posre_Protein_chain_B.itp
    |-- minim.mdp
    |-- ions.mdp
    |-- nvt.mdp
    |-- npt.mdp
    `-- md.mdp


--------------------------------------------------------------------------------
3. SYSTEM DESCRIPTION
--------------------------------------------------------------------------------

Each simulated system consists of Staphylococcus aureus Sortase A in complex
with one of three de novo-designed macrocyclic peptide binder candidates:
SMP01, SMP41, or SMP103.

Within the GROMACS topology:

    Protein chain A = Sortase A
    Protein chain B = macrocyclic peptide

The three peptide–protein complexes were treated using the same general
molecular dynamics preparation and simulation workflow to permit direct
comparison among the systems.


--------------------------------------------------------------------------------
4. MACROCYCLIC PEPTIDE TOPOLOGY
--------------------------------------------------------------------------------

SMP01, SMP41, and SMP103 were modeled as head-to-tail macrocyclic peptides.
The cyclic connectivity is explicitly encoded in the corresponding
topol_Protein_chain_B.itp file for each system.

In each peptide topology, atom 1 corresponds to the backbone nitrogen (N) of
the first peptide residue, whereas the indicated terminal atom corresponds to
the backbone carbonyl carbon (C) of the final peptide residue. The [ bonds ]
section explicitly connects these atoms as follows:


System: SMP01
Peptide residues: Gly207-Lys218
First-residue atom: Gly207:N (atom 1)
Last-residue atom:  Lys218:C (atom 177)
Cyclization bond:   1  177  1


System: SMP41
Peptide residues: Thr207-Gly219
First-residue atom: Thr207:N (atom 1)
Last-residue atom:  Gly219:C (atom 188)
Cyclization bond:   1  188  1


System: SMP103
Peptide residues: Met207-Val219
First-residue atom: Met207:N (atom 1)
Last-residue atom:  Val219:C (atom 189)
Cyclization bond:   1  189  1


These explicit N-to-C bonded topology entries define the head-to-tail
cyclization used during the molecular dynamics simulations. The corresponding
topology files additionally contain bonded terms spanning the cyclization
junction, including dihedral and CMAP terms, confirming that the cyclic
connectivity was incorporated into the bonded peptide topology rather than
being represented solely by spatial proximity of the terminal residues.

Molecular connectivity in GROMACS is defined by the topology. Therefore, the
corresponding topol_Protein_chain_B.itp files provide the primary reproducible
evidence for the macrocyclic representation employed in the simulations.

For direct verification, the relevant entries can be found in the [ bonds ]
section of:

    SMP01/topol_Protein_chain_B.itp
    SMP41/topol_Protein_chain_B.itp
    SMP103/topol_Protein_chain_B.itp

The respective head-to-tail bond entries are:

    SMP01:     1  177  1
    SMP41:     1  188  1
    SMP103:    1  189  1


--------------------------------------------------------------------------------
5. DESCRIPTION OF THE PROVIDED FILES
--------------------------------------------------------------------------------

A. Starting coordinate files
----------------------------

<SYSTEM>.pdb

    Initial peptide–Sortase A complex used for preparation of the corresponding
    molecular dynamics system.

<SYSTEM>_processed.gro

    GROMACS-processed coordinate structure generated during system preparation.

<SYSTEM>_solv_ions.gro

    Solvated and ionized coordinate structure used prior to subsequent energy
    minimization and equilibration.

Here, <SYSTEM> corresponds to SMP01, SMP41, or SMP103.


B. Molecular topology files
---------------------------

topol.top

    Master GROMACS topology file for the corresponding peptide–Sortase A
    simulation system.

topol_Protein_chain_A.itp

    Molecular topology of Sortase A (protein chain A).

topol_Protein_chain_B.itp

    Molecular topology of the corresponding macrocyclic peptide (protein
    chain B). This file contains the bonded molecular connectivity used for
    the peptide during the simulation.

posre_Protein_chain_A.itp

    Position-restraint topology for Sortase A.

posre_Protein_chain_B.itp

    Position-restraint topology for the macrocyclic peptide.


C. GROMACS run-parameter files
------------------------------

minim.mdp

    Parameters used for energy minimization.

ions.mdp

    Parameters used during preparation of the solvated/ionized system.

nvt.mdp

    Parameters used for NVT equilibration.

npt.mdp

    Parameters used for NPT equilibration.

md.mdp

    Parameters used for the production all-atom molecular dynamics simulation.


D. Force-field files
--------------------

charmm36-jul2021.ff/

    CHARMM36 force-field distribution used during preparation and simulation
    of the SMP01, SMP41, and SMP103 complexes.

    This directory is provided as a single shared top-level folder because
    the same force-field distribution was used for all three simulation
    systems. It contains the residue definitions, atom types, bonded and
    nonbonded parameters, water/ion definitions, and other supporting
    force-field files required by the corresponding GROMACS topologies.

    The directory is included to document the exact CHARMM36 force-field
    distribution employed in the reported simulations and to facilitate
    reproduction and inspection of the deposited molecular topologies.


--------------------------------------------------------------------------------
6. FORCE FIELD AND SIMULATION SOFTWARE
--------------------------------------------------------------------------------

The molecular dynamics simulations were performed using GROMACS with the
CHARMM36 force field. The specific force-field distribution employed was:

    charmm36-jul2021.ff

A copy of this force-field directory is included at the top level of this
archive and corresponds to the distribution used during preparation and
simulation of all three peptide-SrtA systems.

The same CHARMM36 force-field distribution was used for SMP01, SMP41, and
SMP103. The force-field directory is therefore provided once rather than
duplicated within each system-specific folder.

The exact GROMACS version, water model, temperature, pressure, integration
timestep, equilibration protocol, production simulation duration, and other
simulation parameters are described in the associated manuscript and are
additionally specified where applicable in the supplied .mdp and topology
files.

--------------------------------------------------------------------------------
7. REPRODUCIBILITY
--------------------------------------------------------------------------------

The files in this repository are intended to provide the small, human-readable
input files necessary to inspect and reproduce the molecular dynamics system
preparation.

In particular, the repository enables inspection of:

    1. the starting coordinates of each peptide-Sortase A complex;
    2. the molecular topology assigned to Sortase A;
    3. the molecular topology assigned to each macrocyclic peptide;
    4. the covalent peptide connectivity used during MD;
    5. the position-restraint definitions;
    6. the GROMACS parameters used for minimization, equilibration, and
       production MD; and
    7. the CHARMM36 force-field distribution used to construct and simulate
       the deposited systems.


--------------------------------------------------------------------------------
8. MOLECULAR DYNAMICS TRAJECTORY AND SIMULATION DATA
--------------------------------------------------------------------------------

Molecular dynamics trajectory and associated simulation-output data are
deposited separately in Zenodo:

Zenodo citation:
    Durojaye, O. A., Baammi, S., Moussaoui, M., EL HADAD, S., Alimoussa, L.,
    Benhida, R., & Daoud, R. (2026). Replicated 2-μs molecular dynamics
    trajectory and simulation data for de novo macrocyclic peptide-Sortase A
    complexes [Dataset]. Zenodo.

DOI:
    https://doi.org/10.5281/zenodo.21888186

The Zenodo dataset contains data from all three independent 2-microsecond
production replicas of the SrtA-SMP01, SrtA-SMP41, and SrtA-SMP103
complexes.

For each replica, the deposited files include the processed molecular
dynamics trajectory (.xtc), production run input file (.tpr), energy file
(.edr), and final coordinate structure (.gro).

To permit deposition of the complete set of replicated simulations within
repository storage constraints, the deposited XTC trajectories were reduced
from the substantially larger original production trajectories by retaining
the protein-peptide complex and temporally subsampling the trajectory at
100-ps intervals. The resulting XTC files therefore provide processed trajectory 
representations of all three independent 2-μs production simulations while 
substantially reducing storage requirements.

The original production simulations were generated and analyzed at the
temporal resolution described in the associated manuscript. The reduced
Zenodo XTC files are provided for data sharing, trajectory inspection, and
reproducibility purposes and should not be interpreted as indicating that
the original molecular dynamics simulations were performed or analyzed
using a 100-ps trajectory-writing interval.


--------------------------------------------------------------------------------
9. ASSOCIATED PUBLICATION
--------------------------------------------------------------------------------

These files accompany the manuscript:

SMP103: a de novo-engineered macrocyclic peptide binder candidate targeting the virulence-associated transpeptidase Sortase A

Authors:

Olanrewaju Ayodeji Durojaye, Soukayna Baammi, Mohamed Moussaoui, Salaheddine EL HADAD, Loubna ALIMOUSSA, Rachid BENHIDA, Rachid Daoud

Journal:
    
    Results in Engineering

DOI:
    (To be added)


--------------------------------------------------------------------------------
10. CITATION
--------------------------------------------------------------------------------

If these simulation input files or trajectory data are used in subsequent
work, please cite the associated publication and the corresponding Zenodo
dataset.

Publication citation:
    Durojaye, O. A., Baammi, S., Moussaoui, M., EL-HADAD, S., Alimoussa, L., Benhida, R., & Daoud, R. (2026). SMP103: a de novo-engineered macrocyclic peptide binder candidate targeting the virulence-associated transpeptidase Sortase A. Results in Engineering, 113447.

Zenodo citation:
    Durojaye, O. A., Baammi, S., Moussaoui, M., EL HADAD, S., Alimoussa, L.,
    Benhida, R., & Daoud, R. (2026). Replicated 2-μs molecular dynamics
    trajectory and simulation data for de novo macrocyclic peptide-Sortase A
    complexes [Dataset]. Zenodo.

DOI:
    https://doi.org/10.5281/zenodo.21888186

--------------------------------------------------------------------------------
11. CONTACT
--------------------------------------------------------------------------------

For questions concerning the simulation setup, data, or deposited files,
please contact the corresponding authors:

Corresponding authors:
    Olanrewaju Ayodeji Durojaye
    Rachid Daoud

Institution:
    Chemical and Biochemical Sciences, Green Process Engineering,
    University Mohammed VI Polytechnic,
    43150 Ben Guerir, Morocco

Email:
    olanrewaju.ayodeji-durojaye-ext@um6p.ma
    rachid.daoud@um6p.ma


--------------------------------------------------------------------------------
12. DATA AVAILABILITY
--------------------------------------------------------------------------------

The molecular dynamics input files required to inspect and reproduce the
simulation setup, including starting coordinates, GROMACS molecular
topologies, position-restraint files, run-parameter files, and the
CHARMM36 force-field distribution used for system preparation and simulation,
are publicly available in this repository.


================================================================================
