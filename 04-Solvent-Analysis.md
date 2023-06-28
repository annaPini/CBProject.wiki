One of the most intriguing part of the system under study was the water surrounding the protein. In the first part of this section we present a brief introduction on water models and in particular on the $TIP3P$ model, that was employed in our simulation. The second part is devoted to a simulation of the water distribution around the protein. We observe how water molecules arrange according to the hydrophobic or hydrophilic nature of the residues. Finally we estimate the accessible surface with the GROMACS tool SASA. 

Modelling water is a challenging task since its microscopic structure at the liquid state it is not known yet and many different models are available. The choice of the water model is determined by
- the size of the system
- the simulation period
- the physical properties that have to be simulated with the most accuracy. 

The most suitable model for our system was the $TIP3P$, This water model is widely used because it is not too computationally demanding. Even to simulate a simple protein in water, a large number of water molecule is required, and their positions and velocity have to be updated at every time step. It is then necessary to have a quite simple water model. More complex models are available, but it is possible to employ them only on small systems, with less than $1000$ water molecules, and for short simulation periods $(\simeq1ps)$. These are not the length and time scales of biophysical systems. 

This model, as many other frequently used, ignores the proton hopping from one molecule to another, which favours the cluster formation. It describes the water as a planar molecule, with three interaction sites, an Oxygen atom and two Hidrogens. The atoms interact due to the Coulomb interaction and are modeled as point like particles. The long range electrostatic interaction is truncated after a cutoff distance. The Oxygen atom also interacts with other molecules by means of the Lennard-Jones interaction.

# WAD

# SASA
A more quantitative way to investigate the distribution of water molecules around the protein consists in using SASA, a GROMACS tool which computes the solvent accessible surface area. The input file consists in all the non solvent atoms, that is the entire protein. Starting from this input the entire surface of the protein is calculated. From the WAD analysis we noticed that some regions of the protein are hydrophilic and some other are hydrophobic.

![sasa-sfe.png](https://github.com/annaPini/CBProject/blob/main/report/figures/sasa/sfe.png) (plot 4)

Plot 4 represents the solvation free energy, calculated according to the interaction between water molecules and the external residues of the protein at a given time. It is highly noisy, probably due to the water molecules moving quickly each frame and sometimes being closer to hydrophilic or hydrophobic segments of the protein. The surface calculated in plot 1 is derived from this solvation free energy.

![sasa-area.png](https://github.com/annaPini/CBProject/blob/main/report/figures/sasa/area.png) (plot 1)
Here is estimated the surface of the protein which is accessible by the solvent for each frame. It seems that the area is increasing until $100000 ps$ and then it oscillates around a constant value. We noticed that the noise is quite high then it is infere which trend the data follow. This is especially the case for (plot 2) with the area per atom over the trajectory. Here we can observe four atoms above $0.4$ (atoms 704, 705, 5383, 5384) which are terminal oxygen for a glutamine groups. The residue is large and very hydrophilic so it makes sense that they tend to be in the exterior in contact with water. In (plot 3) is represented the area per residue over the trajectory and the trend tends to be similar to the one observed in (plot 2). We observe that there are two residues with an area higher than $2$, namely the $222$ and $154$. These correspond to arginine and tyrocine which are again large and hydrophilic groups with the difference that their polar area is even higher than glutamine. 

![sasa-oa.png](https://github.com/annaPini/CBProject/blob/main/report/figures/sasa/oa.png) (plot 2)

![sasa-or.png](https://github.com/annaPini/CBProject/blob/main/report/figures/sasa/or.png) (plot 3)
The first plot (5) represents the volume enclosed by the surface area in each frame, while the second plot represents its respective density. SImilarly to the previous cases, they are very noisy, so we can not make any assumption on the trend.

![sasa-volume.png](https://github.com/annaPini/CBProject/blob/main/report/figures/sasa/volume.png)