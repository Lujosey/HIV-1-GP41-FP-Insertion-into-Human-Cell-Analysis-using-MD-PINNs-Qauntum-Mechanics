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

