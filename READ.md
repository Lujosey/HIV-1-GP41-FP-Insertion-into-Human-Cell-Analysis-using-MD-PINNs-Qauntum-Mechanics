
## 1.0 Research Project Overview
This research work is still embryonic but seeks to bridge structural virology, statistical mechanics, quantum-level chemical accuracy, and scientific machine learning to solve one of the hardest multi-scale problems in biophysics: capturing the free-energy landscape of HIV-1 gp41 fusion peptide insertion into the host membrane.
Resolving the entropic-enthalpic compensation during membrane insertion—where lipid tail disordering fights against hydrophobic burial and peptide conformational entropy—is notoriously intractable with standard classical Molecular Dynamics (MD) due to timescale limitations and force-field polarization approximations.
### Technical Hurdles & Directory Fixes
The interconnection of different pillars of thesis

• Quantum-Corrected Dynamics (QM/MM or Neural Network Potentials): Standard classical force fields struggle with the sharp dielectric gradient at the membrane-water interface and local protonation shifts of the N-terminal fusion peptide. Quantum corrections ensure accurate solvation energetics and hydrogen-bonding networks during early insertion.
• Entropic-Enthalpic Barrier Resolution: Using enhanced sampling (e.g., Metadynamics, Umbrella Sampling) paired with your quantum-corrected potentials allows you to decompose the Potential of Mean Force (\(\Delta G\)) into its enthalpic (\(\Delta H\)) and entropic (\(-T\Delta S\)) components across collective variables like insertion depth and tilt angle.
• Physics-Informed Neural Networks (PINNs): Instead of relying purely on brute-force trajectory sampling, PINNs allow you to encode governing physical laws—such as the Fokker-Planck equation, Smoluchowski diffusion, or continuum membrane elasticity (Helfrich Hamiltonian)—directly into the loss function to reconstruct the high-dimensional free-energy surface and transition rates from sparse data.
• Mechanobiological Digital Twin: Tying the molecular insertion energetics to mesoscale membrane mechanics (curvature stress, stalk formation, and gp41 six-helix bundle refolding forces) creates a predictive model capable of testing how membrane tension, lipid composition (e.g., cholesterol rafts), or fusion inhibitors alter the barrier.

Key Technical Challenges You Will Likely Navigate

• Scale Bridging: Ensuring thermodynamic consistency when passing parameters from quantum-corrected atomistic simulations into continuum mechanobiological models without double-counting entropic contributions.
• PINN Training Stability: High-dimensional PDEs governing stochastic dynamics often suffer from stiff gradients and competing loss terms (data loss vs. physics residual loss), requiring adaptive weighting schemes or causal training.
• Collective Variable (CV) Selection: Capturing both peptide conformational changes (e.g., \(\alpha \)-helix to \(\beta \)-sheet transitions at high peptide-to-lipid ratios) and local lipid bilayer deformation simultaneously.
