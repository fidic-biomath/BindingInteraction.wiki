# MHC BindingInteraction pipeline Manual
 
## Overall
 
The MHCBI pipeline has four stages (including an optional step in the last stage), each stage having its own algorithm (named here as steps).

The **First step** modifies PDB structure (input) by adding water molecules using the Dowser program and performs some optimization procedures for refining PDB geometry. At the end of this step a PDB file and .arc file (MOPAC output) are used as input for the **Second step**.

The Second step uses First step output and listm.log for building new structures according to the written orders in listm.log: the new structures are named here as mutations.

Each mutation is performed by the Dunbrack library using the chimera program. Multiple amino acid changes can be made for the same PDB structure. To sum up, the Second step creates new similar protein geometries from the initial PDB structure in the First step.  After creating new geometries, the Second step performs partial optimizations.

The listm.log file has the usage instructions for creating new PDB structures. Read the listm.log file completely before writing your mutation list. There are two examples of writing a mutation list for mono- and multiple-substitutions. The only part that you are going to change is explicitly explained in the listm.log between

## To sum up

| Step | Instruction                                         | Command                 |   |   |
|------|-----------------------------------------------------|-------------------------|---|---|
| 1    | Set work and PDB directories                        | ./pre-run.sh (option 1) |   |   |
| 2    | Configure folders and scripts for the   new project | ./pre-run.sh (option 2) |   |   |
| 3    | Run the MHCBI pipeline                              | ./pre-run.sh (option 3) |   |   |

## Hierarchy

