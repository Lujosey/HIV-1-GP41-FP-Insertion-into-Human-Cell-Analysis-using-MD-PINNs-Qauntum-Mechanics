
### GROMACS Software
Groningen Machine for Chemical Simulations (GROMACS) is an open source molecular dynamics (MD) software used to computationally simulate Newtonian motion equations for systems in drug discovery field and several other bio-chemical computations.
GROMACS is one the fastest and most versatile MD engines on the market, which uses Single Instruction, Multiple Data (SIMD) intrinsics to support homogenous acceleration on different GPU platforms, mainly optimised for simulations of proteins, lipids and nucleic acids.
The software support several major force fields including CHARMM, which was used in this research work. It also comes with large libraries of command line tools for trajectory analysis of RMSD/RMSF calculations, hydrogen bond analysis, and free energy estimate.

### Environment Specification
*   **Subsystem Layer:** Windows Subsystem for Linux (WSL2)
*   **Linux Distribution:** Ubuntu Linux via Windows Terminal (`Admin` elevation)
*   **MD Engine Package:** GROMACS Version `2023.3-Ubuntu_2023.3_1ubuntu3`
*   **Python Engine Stack:** Python version `3.12.x` configured with `PyTorch (v2.11.0)` with CUDA runtime bindings and `DeepXDE (v1.15.0+)`

*   To get GROMACS running from a downloaded source file (the zip or tarball), you need to compile it. Unlike standard apps, it doesn't come as a simple "double-click" installer because it needs to be optimized for your specific computer hardware.
If you are on Windows, the most stable way to run GROMACS is by using Windows Subsystem for Linux (WSL).

Quick Start Guide (Linux or macOS)

If you are already in a terminal environment, follow these "quick and dirty" steps:
1. Unpack the file: Unzip or untar the file you downloaded.bash
tar xfz gromacs-2024.x.tar.gz
cd gromacs-2024.x
2. Create a build folder: GROMACS requires an "out-of-source" build to keep your code clean.bash
mkdir build
cd build
Use code with caution.
3. Configure with CMake: This checks if your system has the right compilers (like gcc or clang) and tools.bash
cmake .. -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON
Use code with caution.
4. Build and Install: This creates the actual program and moves it to your system folders.bash
make
make check (optional but recommended to verify it works)
sudo make install
Use code with caution.
5. Activate GROMACS: To make the gmx command work in your terminal, you must "source" the setup file.bash
source /usr/local/gromacs/bin/GMXRC
Use code with caution.

Alternative: Use a Package Manager (Recommended for Beginners)

If compiling from the zip file feels too complex, you can skip it entirely by using a package manager which does the work for you:
• Ubuntu/WSL: sudo apt install gromacs
• Conda: conda install -c conda-forge gromacs
• Mac (Homebrew): brew install gromacs


### Installation of GROMACS in WSL Ubuntu

1. Create your Linux Account

The window should be asking you to create a username and password.
• Username: Type a simple name (like your first name, no spaces) and press Enter.
• Password: Type a password. IMPORTANT: As you type, the cursor will not move, and you won't see any stars or dots. This is a security feature. Just type it blindly and press Enter.
• Retype: It will ask you to type the password again to confirm.

2. Update the System

Once you see a green or white prompt like yourname@yourcomputer:~$, you are ready to type commands. Type this exactly and press Enter:
bash
sudo apt update
Use code with caution.
• It will ask for the password you just made. Type it (again, it will be invisible) and press Enter.
• This refreshes the list of available software.

3. Install GROMACS

Now, type this command to have the system automatically download and install GROMACS for you:
bash
sudo apt install gromacs
Use code with caution.
• When it asks "Do you want to continue? [Y/n]", type Y and press Enter.

4. Verify the Installation
- Once the stops scrolling, check if it worked by typing:
- bash: gmx
- Use code with caution
- If you see a logo made of text and a quote at the bottom, congratulations! You have successfully installed GROMACS.

---
Now, to actually use it, you need to get your files (like the ones from that zip or any protein files you have) into this Linux window.

How to see your Windows files in Linux

Your Windows "C" drive is "mounted" inside this black window. To see your Windows Downloads folder, type this exactly:
bash
cd /mnt/c/Users/enter your own username
Use code with caution.

Gromacs Test Command:

Once you are in that folder, type ls (short for "list") to see your files. To see if GROMACS is truly ready to work, try this "check" command:
bash
gmx help commands
Use code with caution.

---

===================" >> project_log.txt 

