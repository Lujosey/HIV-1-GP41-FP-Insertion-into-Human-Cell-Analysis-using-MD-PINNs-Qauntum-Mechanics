markdown# 📔 Technical Lab-Book & Comprehensive Project Log: GROMACS Deployment, Baseline Verification, and HIV-1 gp41 Fusion Peptide System Specification

**Date:** September 8, 2026  
**Author:** E. Matare  
**Category:** Molecular Dynamics Workflow / Environment Setup / Machine Learning Integration  
**Tags:** WSL, Ubuntu, GROMACS-2023, HEWL, HIV-1 gp41, Fusion Peptide, CHARMM36m, POPC, MDAnalysis, PyTorch, DeepXDE, PINN  

---

## 1. Background
The project will utilize the unique expertise derived from mechanical engineering and CFD to accurately characterize fluid flow through complex biological microenvironments, such as the dense porous media of lymphoid tissues or mucosal linings of the genital tract. Individual cells and viral particles will be treated as discrete agents within the ABM framework, their movement and interactions dynamically informed by the underlying, physics-based flow fields derived from microscale CFD simulations. To circumvent the high computational cost and time constraints associated with extensive CFD modeling, the research will incorporate advanced Artificial Intelligence (AI) techniques, specifically leveraging Physics-Informed Neural Networks (PINNs) as high-speed surrogate models.
Keywords: Agent-Based Modelling, Computational Fluid Dynamics (CFD), Artificial Intelligence (AI), Physics-Informed Neural Networks (PINNs), Digital Twin, Biomechanics, Viral Transport Dynamics, Computational Immunology.

## 2. Research Methodologies
A complex web of different software tools are likely to be used, however, at this stage it is not possible to identify all of them with certain, since the project is still at an embryonic stage. Tentatively, the list and subsequent synopsis thereof will be used as a reference of departure.

### Data Quality and Availability
Acquiring high-quality, representative biological data to parameterize and validate the models can be difficult due to privacy concerns and the lack of standardization across clinical sites.
### Model Validation and Reproducibility 
Because the research is novel, established benchmarks might be limited. Demonstrating that the model's predictions are physically accurate, biologically plausible, and reproducible will be a major but crucial task.
### Molecular Dynamics (MD) Engine
Used to run the large-scale physical simulations of the gp41 trimer refolding and striking the lipid bilayer, producing trajectories, force profiles, and conformation states over hundreds of nanoseconds

### Machine Learning & PIIN Framework
The PINN will need source of data to enable the rationalisation of the problem in “real world” and can be achieved by extraction of AA23 FP tip relative to the phosphate plane using All-Atom Molecular Dynamics trajectories. The splaying labelling is then done to the frames from the simulation to mark the bouncing as “Failed Contact” or otherwise “Successful Insertion” It is also important to calculate the Solvent Accessible Surface Area for each timestep of the projectile because this informs the PINN the exact time the water cage breaks (Ceriotti, et al., 2016).


## 2.1 Environment Build & Core Engine Configuration

To establish a stable high-performance computing baseline on Windows 11 without native compilation conflicts, a sandboxed Linux subsystem environment was deployed.

### GROMACS Software
Groningen Machine for Chemical Simulations (GROMACS) is an open source molecular dynamics (MD) software used to computationally simulate Newtonian motion equations for systems in drug discovery field and several other bio-chemical computations.
GROMACS is one the fastest and most versatile MD engines on the market, which uses Single Instruction, Multiple Data (SIMD) intrinsics to support homogenous acceleration on different GPU platforms, mainly optimised for simulations of proteins, lipids and nucleic acids.
The software support several major force fields including CHARMM, which was used in this research work. It also comes with large libraries of command line tools for trajectory analysis of RMSD/RMSF calculations, hydrogen bond analysis, and free energy estimate.

### Environment Specification
*   **Subsystem Layer:** Windows Subsystem for Linux (WSL2)
*   **Linux Distribution:** Ubuntu Linux via Windows Terminal (`Admin` elevation)
*   **MD Engine Package:** GROMACS Version `2023.3-Ubuntu_2023.3_1ubuntu3`
*   **Python Engine Stack:** Python version `3.12.x` configured with `PyTorch (v2.11.0)` with CUDA runtime bindings and `DeepXDE (v1.15.0+)`

### Exact Deployment Command History
Powershell Setup:
```powershell
wsl --install -d Ubuntu
# [System Reboot Executed Here to Initialize WSL Kernel Hooks]
```

Ubuntu Bash Setup:
```bash
sudo apt update
sudo apt install gromacs
~/.local/bin/pip install --user pandas torch deepxde mdanalysis matplotlib --break-system-packages
gmx
```

### Output and System Verification
GROMACS environment and PyTorch machine learning dependencies confirmed active. The system successfully returned the operational syntax manual and the Rosalind Franklin quote block, verifying package integrity.

---

## 2.3 Sandbox Verification Run: HEWL Processing & Path Troubleshooting

Before deploying the primary gp41 membrane workspace, a validation study was executed using Hen Egg-White Lysozyme (PDB ID: 1AKI) to verify file handling, cleaning scripts, and the `pdb2gmx` topology parser.
After successfully downloading the 1AK1 lysozyme from the RCSB repository, it was cleaned  to strip crystal waters type. This process removes background water molecules which were frozen in the of original protein structure when the x ray was taken. These molecules adversely affect the experiment equilibrium and cause crash due to high local forces, and mixed water modes can upset the energy minimisation steps by reducing protein relaxation. They also change system sizes and charge constraints, it is ideal to start afresh knowing the exact number of molecules and ions in the experiment especially for the solvation step. The original file  1AKI has "crystal waters" (labeled HOH) that we need to remove before we start. 
The next step is to convert your protein into GROMACS-readable files and adds hydrogen atoms.
Then the GROMACS topology ( molecular  weight, bonds, and charge) is  generated because the original PDB file shows how atoms are connected in XYZ configuration but not how they are connected and behave. This process makes Gromacs take those static coordinates and produces topology file which identifies bonds and connections, assigns  force field parameters (electric energy of atoms, stiffness and how much they bend and add hydrogen atoms which are too small for xrays, making this an all-atom. 
GROMACS will open and an OPLS-AA/L all-atom force field number is selected, is it usually 15 on the list. GROMACS will immediately process your protein and output several files directly into your folder:


### Technical Hurdles & Directory Fixes
1.  **Automated Download Failure:** Standard terminal fetching commands (`wget`) pulled the web interface wrapper (HTML) rather than the raw structural text stream. This caused a fatal error downstream: `Fatal error: An input file contains a line longer than 4096 characters... in fgets2`.
2.  **Resolution Protocol:** The file was manually downloaded via the Windows browser engine from the RCSB repository in pure PDB text format and mapped directly from the Windows directory path into the Linux directory layer.

### Commands & Processing Pipeline
```bash
mkdir lysozyme_tutorial && cd lysozyme_tutorial
cp /mnt/c/Users/ematare/Downloads/1AKI.pdb .

The original file has "crystal waters" (labeled HOH) that we need to remove before we start. Use this command to create a "clean" version: 1
grep -v HOH 1AKI.pdb > 1AKI_clean.pdb
gmx pdb2gmx -f 1AKI_clean.pdb -o 1AKI_processed.gro -water spce -ff oplsaa
```

### Parameter Selection & Run Analytics
Configured utilizing **Option 15 (OPLS-AA/L all-atom force field)** paired with the **SPC/E water model**. The run completed without warnings, yielding the structural coordinate files (`.gro`) and the core system master blueprint file (`topol.top`). Following system solvation and neutralization via 8 Chloride (Cl⁻) ions using `gmx genion`, a 1-nanosecond unconstrained Production MD phase was executed under NPT conditions at 300 K (Average: 300.011 K, RMSD: 1.76 K) clocking a sustained performance benchmarking speed of **~28 ns/day**.

---

===================" >> project_log.txt 
