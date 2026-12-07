# hiv-gp41-md-pinn
Electronic Lab-Book &amp; Workflow Registry for PhD Research: HIV-1 gp41 MD Simulations &amp; PINN Dynamics.
## 2.4 Targeted Simulation Framework: HIV-1 gp41 Fusion Peptide System Architecture
Although the GROMACS set up of the box, topology, equilibrium and production remains materially the same, the biological context of the HIV gp41 Fusion Peptide (FP)requires more specialised approach. While the HEWL lysozyme is soluble protein which can live in water, the gp41 FP interacts with and inserts into lipid membranes. This set up cannot be run in water therefore the lipid bilayer shall be built first using the lipids like POPC (Phosphatidylcholine) and DDPC (Dipalmitoyl phosphatidylcholine) on industry-standard tools like CHARMM-GUI Membrane Builder and then inserted into the membrane. The gp41 FP is downloaded as a PB file and a small segment of around 16-35 molecules are studied. For this study the protein was accessed from the RCSB Protein Data Bank as NRM structure of PDB ID: 2PJV.
The conformational flexibility of the HIV peptide reflects plasticity which enables morphological transformations from β-sheets to α-helical Gamma depending on the prevailing conditions of the compositional environment and cholesterol levels. 
The timescale of the insertion of the FP into host cell takes a larger timeframe than 1ns, possibly microseconds and Coarse-Grain (CG) simulation software such as the Martini 3 are utilised to speed up the process.
After acquiring the PB files and uploaded into CHARMM-GUI Membrane Builder and the protein orientation which sets the protein at the surface or partially inserted because the Orientation of Proteins in Membranes (OPM) database realises that the HIV 1 gp41 FP is a surface-seeking peptide, automatically tilts and places it at the right insertion depth inside the lipid. Once the gp41 peptide was set up in the vertical position by aligning the first principal axis along the Z axis, the next step was to place the lipid around it. The most preferred lipids which mimic human cell environment are the POPC or a variation of POPC/POCE/Cholesterol. The field forces used in this experiment are CHARMM36m since they are much efficient at simulating lipids. The membranes need the simulation to have a more steady slow start to allow the lipids to pack tightly around the FP without the set-up explosion.
The membrane POPC was created with a 128 lipids which was appropriately selected for the computer hardware utilised in this experiment. The solvation and ionisation are automatically executed to reach the desired NaCI of 0.15 M concentration. The box size is determined by specifying 64 lipids in the X and Y axis, the Z axis to determine the thickness of the water was set at 30Å to have enough protection of the bulk of the protein from interaction with its “ghost” image during simulation. The final box size was 6.7nm x 6.7nm x 10nm and contained 41 893 atoms. The final check on the system also proved that the gp41 and the lipids were well positioned and showed no signs of protein surface penetration or lipid ring penetration. The final temperature of 303.15K was retained as membranes tend to behave better at temperatures slightly above 300K. After final set up and generation,  the files were downloaded to be uploaded into GROMACS.
The files uploaded into Ubuntu were unpacked to run the 6 step automatic equilibration process in GROMACS before running the simulation. The minimisation process at the beginning of the process ensured that the membranes would not overlap. The initial stage keeps both the lipids and peptides restrain together by field force and gradually released to avoid the membrane from exploding while the water settles. After minimisation the temperature needed to be raised from 0K to 303.15K slowly enough to avoid drifting away of the lipids and peptide out of their positions on a simulation set-up with 125 000 timesteps. The second step was to adjust the size of the box as the lipids find their natural density by exerting an atmospheric condition which resulted in the box size changing slightly. The simulation uses field force to place the lipids around the gp41 peptide finishing the equilibration process by defining the final coordinates.  The negative value of the potential energy also meant that the gp41 system as now stable and relaxed. The final product of this simulation is a stable and ready-to-run set up for further Molecular Dynamics analysis.

The next step was to install the MDAnalysis and DeepXDE to run further analysis of the gp41 fusion peptide, turning its trajectory data into Python code pipeline, beyond just the number of atoms, required for the PINN Mechanobiological Digital Twin (MDT). Running the experiment through the above software shifts the GROMACS Computational Physics into data science. In this step, MDAnalysis SASA script revolves the research activity from merely running a simulation into extraction of the physics laws underlying the HIV fusion while DeepXDE acts the Artificial Intelligence data science engine resolving the Entropic-Enthalpic Barrier. The DeepXDE Machine Learning was set up with 41 893 atoms over 101 frames and used to analyse how the HIV peptide was sitting in the membrane by comparison of centre of mass of the gp41 with that of the lipid bilayer. This also calculated the physical distance between molecules in the system as this information is essential for insertion force analysis. The results of the Python showed a line which almost flat, with an average of RMSD of 2.16 Ångströms and enthalpic energy noise spikes of 0.35 Ångströms, meaning the centres of gravity of the peptide and lipid bilayer were perfectly aligned, any future simulation changes from this equilibrium position will represent the insertion force. 

### 2.4.1 Molecular System Parameters
*   **Simulated Construct:** HIV-1 gp41 **Fusion Peptide (FP)** segment.
*   **Source Structure:** Solution NMR structure (**PDB ID: 2PJV**, originally bound to DPC micelles).
*   **Residue Range & Sequence:** Residues 1–22; Primary Sequence: `AVGIGALFLGFGAAGSTMGARS`.
*   **Oligomeric State:** Monomer (configured for local exploratory baseline stability testing).
*   **Initial Membrane Orientation:** The longitudinal helical axis of the peptide was oriented parallel to the membrane normal (Z-axis).
*   **Peptide Placement:** The construct was **pre-inserted** symmetrically into the center of the hydrophobic core of the lipid bilayer during coordinate generation via CHARMM-GUI.

### 2.4.2 Membrane & Force-Field Specification
*   **Preparation Tool:** CHARMM-GUI Membrane Builder.
*   **Force Field Registry:** **CHARMM36m** (explicitly port-optimized for coupled lipid-protein interfacial boundaries).
*   **Lipid Matrix Composition:** Pure, symmetrical **1-palmitoyl-2-oleoyl-sn-glycero-3-phosphocholine (POPC)** bilayer matrix.
*   **Lipid Allocation:** 64 lipids in the upper leaflet, 64 lipids in the lower leaflet (**128 POPC molecules total**).
*   **Solvation Phase:** Explicit **CHARMM-modified TIP3P** water model (**8,135 water molecules**).
*   **Ion Concentration:** Neutralized with explicit counter-ions to achieve a **0.15 M NaCl** physiological concentration (20 Na⁺ [`POT`] / 20 Cl⁻ [`CLA`]).
*   **Initial Box Dimensions:** Orthorhombic cell geometry (X × Y × Z ≈ 7.2 nm × 7.2 nm × 10.1 nm).
*   **Total System Size:** **41,893 explicit atoms**.

### 2.4.3 Mandatory Non-Bonded `.mdp` Configuration Parameters for CHARMM36m Bilayers
To prevent artificial membrane distortion or structural artifacts, the non-bonded force-switching parameters in GROMACS strictly replicate native CHARMM formatting. The following parameter blocks are established for the minimization and equilibration runs:

```ini
cutoff-scheme    = Verlet      ; Pair list generation scheme
vdwtype          = Cut-off     ; Treat Van der Waals via cutoff
vdw-modifier     = Force-switch; Smoothly switch forces over a set window
rlist            = 1.2         ; Neighbor list cutoff distance (nm)
rvdw             = 1.2         ; Van der Waals cutoff distance (nm)
rvdw-switch      = 1.0         ; Distance where force switching begins (nm)
coulombtype      = PME         ; Particle Mesh Ewald for long-range electrostatics
DispCorr         = no          ; Long-range dispersion corrections must be off for lipid bilayers
```

---

## 2.5 Chronological Execution Logs & Stepwise Equilibration Phase Tracking

The system was relaxed through a rigorous multi-stage minimization and equilibration sequence prior to the production stage to allow the lipid tails to pack around the newly introduced peptide helix.

### 2.5.1 Granular Step-by-Step Simulation Protocol Breakdown

*   **Step 6.0: Energy Minimization (EM)**
    *   Input Coordinates / Script: `step5_input.gro` / `step6.0_minimization.mdp`
    *   Ensemble / Algorithm: Steepest Descent (Target Criterion: \(F_{\text{max}} < 1000 \text{ kJ/mol/nm}\))
    *   Timestep / Duration: N/A / Max 5000 steps
    *   Thermostat / Barostat Settings: None
    *   Position Restraints (k): Protein Backbone: 4000, Side Chains: 2000; Lipid Headgroups: 1000
    *   Output Frequency: N/A
    *   *Result Metrics:* Converged cleanly in **1,075 steps**.
        *   Potential Energy (\(E_{pot}\)) = -4.0926075 x 10⁵ kJ/mol
        *   Maximum Force (\(F_{max}\)) = 9.0395886 x 10² kJ/mol/nm on atom 10543.
        *   Norm of Force = 2.0121827 x 10¹ kJ/mol/nm.

*   **Step 6.1: NVT Equilibration & Thermal Initialization**
    *   Input Coordinates / Script: `step6.0.gro` / `step6.1_equilibration.mdp`
    *   Ensemble / Algorithm: NVT / MD Integrator
    *   Timestep / Duration: 1 fs / 125 ps (125,000 steps)
    *   Thermostat / Barostat Settings: Berendsen Thermostat (303.15 K, \(\tau_t = 1.0\text{ ps}\), split coupling groups: `SOLU` for peptide, `MEMB` for lipids, `SOLV` for water/ions)
    *   Position Restraints (k): Protein Backbone: 4000, Side Chains: 2000; Lipid Headgroups: 1000
    *   Output Frequency: Every 50,000 steps
    *   *Result Metrics:* Completed successfully. Trajectory records indicate fluid lipid tail settlement under rigid heavy-atom position restraints.

*   **Step 6.2: NPT Equilibration (Initial Density & Pressure Balancing)**
    *   Input Coordinates / Script: `step6.1.gro` / `step6.2_equilibration.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 1 fs / 125 ps (125,000 steps)
    *   Thermostat / Barostat Settings: Berendsen Thermostat (303.15 K) / Berendsen Semi-Isotropic Barostat (1.0 bar, \(\tau_p = 5.0\text{ ps}\))
    *   Position Restraints (k): Protein Backbone: 2000, Side Chains: 1000; Lipid Headgroups: 400
    *   Output Frequency: Every 50,000 steps
    *   *Result Metrics:* Achieved sustained rendering performance clocking **5.655 ns/day** (Wall Time: 31 minutes, 49 seconds). System box dimensions compressed smoothly to accommodate real-world lipid-packing density.

*   **Step 6.3: NPT Equilibration (Timestep Escalation)**
    *   Input Coordinates / Script: `step6.2.gro` / `step6.3_equilibration.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 2 fs / 250 ps (125,000 steps)
    *   Thermostat / Barostat Settings: Berendsen Thermostat (303.15 K) / Berendsen Semi-Isotropic Barostat (1.0 bar)
    *   Position Restraints (k): Protein Backbone: 1000, Side Chains: 500; Lipid Headgroups: 400
    *   Output Frequency: Every 50,000 steps

*   **Step 6.4: NPT Equilibration (Restraint Step-Down Stage 1)**
    *   Input Coordinates / Script: `step6.3.gro` / `step6.4_equilibration.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 2 fs / 500 ps (250,000 steps)
    *   Thermostat / Barostat Settings: Berendsen Thermostat (303.15 K) / Berendsen Semi-Isotropic Barostat (1.0 bar)
    *   Position Restraints (k): Protein Backbone: 500, Side Chains: 200; Lipid Headgroups: 200
    *   Output Frequency: Every 50,000 steps
    *   *   **Step 6.5: NPT Equilibration (Restraint Step-Down Stage 2)**
    *   Input Coordinates / Script: `step6.4.gro` / `step6.5_equilibration.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 2 fs / 500 ps (250,000 steps)
    *   Thermostat / Barostat Settings: Berendsen Thermostat (303.15 K) / Berendsen Semi-Isotropic Barostat (1.0 bar)
    *   Position Restraints (k): Protein Backbone: 200, Side Chains: 50; Lipid Headgroups: 40
    *   Output Frequency: Every 50,000 steps

*   **Step 6.6: NPT Equilibration (Production Ensemble Transition)**
    *   Input Coordinates / Script: `step6.5.gro` / `step6.6_equilibration.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 2 fs / 500 ps (250,000 steps)
    *   Thermostat / Barostat Settings: **Nosé-Hoover Thermostat** (303.15 K, split coupling groups) / **Parrinello-Rahman Semi-Isotropic Barostat** (1.0 bar, \(\tau_p = 5.0\text{ ps}\), compressibility = 4.5 × 10⁻⁵ bar⁻¹)
    *   Position Restraints (k): Protein Backbone: 50, Side Chains: 0; Lipid Headgroups: 0
    *   Output Frequency: Every 50,000 steps

*   **Step 7: Production MD Baseline Run**
    *   Input Coordinates / Script: `step6.6.gro` / `step7_production.mdp`
    *   Ensemble / Algorithm: NPT / MD Integrator
    *   Timestep / Duration: 2 fs / **10.0 ns** (5,000,000 steps)
    *   Thermostat / Barostat Settings: **Nosé-Hoover Thermostat** (303.15 K, split groups) / **Parrinello-Rahman Semi-Isotropic Barostat** (1.0 bar)
    *   Position Restraints (k): **None (Fully Unrestrained)**
    *   Output Frequency: Every 50,000 steps (Data sampled every 100 ps, total 101 frames)

---

## 2.6 Unrestrained Trajectory Performance (10 ns Initial Stability Check)

The 10 ns production phase functions strictly as an **initial stability check** to assess structural drift under the CHARMM36m force field, rather than as a complete biological validation. 

### Trajectory Evaluation Averages
Post-processing calculations were carried out on the local drive using structural tracking utilities (`gmx rmsd`, `gmx sasa`, `gmx energy`) to pull thermodynamic metrics across the 101 saved frames:
*   **Structural Deviation (RMSD):** The protein backbone reached an early-stage plateau at a mean value of **0.216 nm** (reported correctly in nanometers, avoiding squared notation metrics).
*   **System Temperature:** Maintained structural distribution profile centering tightly around **303.11 K**.
*   **System Pressure:** Fluctuated around a mean of **1.03 bar** (consistent with small-system NPT noise components).
*   **Density Profile:** Consolidated uniformly at an average liquid density phase of **1012.4 kg/m³**.
*   **Hydrophobic Solvation Boundary (SASA):** Calculated via `gmx sasa`. The mean solvent accessible surface area settled at **22.0 nm**, confirming that the hydrophobic peptide segment remained stably shielded from full solvent contact within the lipid tails.
*   **Center-of-Mass (COM) Displacement:** Tracked using a custom script (`track_harpoon.py`). The absolute vertical distance between the peptide COM and the POPC phosphorus bilayer reference matrix coordinates calculated out to an anchored deviation of just **0.20 Å**.

>    **Scientific Boundary Note:** These trajectory calculations serve strictly as an initial equilibration and setup stability check. They do not represent a validation of full biological thermodynamic equilibrium.

---

## 2.7 Machine Learning Regression: Stationary-Baseline Verification Test

To test data parsing protocols, a prototype machine learning pipeline was constructed using **DeepXDE** on top of a **PyTorch** mathematics backend. At this stage, this routine serves strictly as a **stationary-baseline or trajectory-smoothing test** to filter out thermal noise; it is insufficient to claim a force landscape or a free-energy insertion barrier.

### Feature Extraction Configuration (`prep_pinn_data.py`)
A custom Python parsing wrapper script was executed locally to condense the **277 explicit atoms** constituting the 22-residue "Harpoon" index group into regularized space-time arrays:

```csv
time_ps,z_dist_angstrom,rad_gyration
0.0,-0.20916824475580142,8.935861281913178
100.0,-0.4420380220125324,9.262409053916135
200.0,-0.3650672778363173,9.383931593378756
300.0,0.4072002245749218,8.991424275292758
```

### Neural Network Infrastructure (`train_gp41_pinn.py`)
*   **Input Layer (X):** Time (t) in picoseconds.
*   **Hidden Network Architecture:** Fully connected Feed-Forward Neural Network (`dde.nn.FNN`) mapped across 3 layers of 20 neurons each ``, utilizing hyperbolic tangent (\(\tanh\)) activations and Glorot Normal weight initializations.
*   **Output Layer (Y):** Spatial separation, Z-axis tracking distance in Angstroms.
*   **Regularization Term:** Constrained via a basic first-order differential velocity check:
    $$\mathcal{L}_{\text{physics}} = \frac{dz}{dt} - 0 = 0$$
*   **Optimization Framework:** Run across 2,000 iterations via the Adam algorithm (lr = 0.0005). The loss function converged efficiently:
    *   Final Train Loss = **6.27 × 10⁻¹**
    *   Final Test Loss = **6.27 × 10⁻¹**
    *   Wall Execution Time = **4.588 seconds**
*   **Result Evaluation:** The process generated a smoothed path configuration output (`pinn_physics_baseline.png`). 

>   **Model Limitation Statement:** This routine functions strictly as a data-regression tracker and trajectory-smoothing baseline verification test. It is not currently parameter-mapped to calculate activation landscapes, thermodynamic free energy profiles, or force-penetration mechanics.

---

## 2.8 Steered Molecular Dynamics (SMD) Project Strategy Plan

Prior to deployment on the High-Performance Computing (HPC) parallel cluster infrastructure, a detailed **Steered Molecular Dynamics (SMD)** strategy has been prepared. This stage is designed to map active-force profiles rather than the stationary conditions verified locally.

### ⚙️ Pre-Compiled Configuration Parameters (`pull.mdp` directives)
```ini
pull                     = yes
pull_ncoords             = 1          ; Single reaction coordinate tracking
pull_ngroups             = 2          ; Pulled target and reference matrix
pull_group1_name         = Harpoon    ; Target index mapping containing the 277 peptide atoms
pull_group2_name         = POPC       ; Bilayer phosphorus coordinate reference matrix
pull_coord1_type         = umbrella   ; Harmonic spring constraint potential
pull_coord1_geometry     = distance   ; Direct coordinate vector tracking
pull_coord1_dim          = N N Y      ; Axis constraint: Unidirectional pulling along Z-normal
pull_coord1_groups       = 1 2        ; Pull Group 1 relative to Group 2
pull_coord1_start        = yes        ; Begin pulling from local starting position
pull_coord1_rate         = 0.01       ; Velocity constraint: 0.01 nm/ps
pull_coord1_k            = 1000       ; Constant spring stiffness: 1000 kJ/mol/nm^2
```

### Pull Group, Direction, and Boundaries Definition
*   **Pull Group:** Group `Harpoon` (consisting of all 277 explicit atoms of the 22-residue peptide).
*   **Reference Group:** Group `POPC` (specifically mapping the phosphorus atoms of the lipid matrix to represent the bilayer center).
*   **Pulling Direction:** Unidirectional pulling along the Z-axis (membrane normal vector).
*   **Spring Constant (k):** $1000 \text{ kJ}\cdot\text{mol}^{-1}\cdot\text{nm}^{-2}$.
*   **Pulling Velocity (v):** $0.01 \text{ nm/ps}$.
*   **Statistical Replication Strategy:** 5 independent configuration runs initialized with randomized velocity fields from frame snapshots extracted from the 10 ns baseline check trajectory.
*   **Expected Diagnostic Outputs:** `pullx.xvg` (displacement tracking values) and `pullf.xvg` (force vectors over time).
*   **Success Evaluation Criteria:** A calculation run will count as valid if it reveals a clean, reproducible force-extension curve that highlights a peak mechanical resistance profile without box-boundary artifacts or unphysical structural distortions.
*   **Failure Evaluation Criteria:** Excessive peptide tilting that introduces lateral friction along the X/Y coordinates will classify the simulation run as unsuccessful.

---

## 2.9 Automated Verification & Logging Script (`log_system_state.sh`)

To maintain strict reproducibility across systems, a shell script has been deployed to automatically verify directory dependencies and append environment markers directly to the log workspace:

```bash
#!/bin/bash
echo "=== PROJECT LOG: RUNNING ENVIRONMENT CHECK ===" >> project_log.txt
date >> project_log.txt
echo "Current directory: \$(pwd)" >> project_log.txt
echo "=== TARGET FILES PRESENT ===" >> project_log.txt
ls -lh step7_production.gro topol.top index.ndx pull.mdp pinn_training_data.csv >> project_log.txt
echo "=== COMPUTE ENVIRONMENT DETECTED ===" >> project_log.txt
python3 -c "import torch; print('PyTorch version:', torch.__version__)" >> project_log.txt
python3 -c "import deepxde as dde; print('DeepXDE version:', dde.__version__)" >> project_log.txt
echo "==============================================" >> project_log.txt

h version:', torch.__version__)" >> project_log.txt python3 -c "import deepxde as dde; print('DeepXDE version:', dde.__version__)" >> project_log.txt echo "==============================================" >> project_log.txt 
