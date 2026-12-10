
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



---

===================" >> project_log.txt 

