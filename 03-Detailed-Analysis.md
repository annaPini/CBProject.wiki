In this section we analyse in detail the dynamics of the mt2_rep0 trajectory, because we noticed a particular behaviour in the evolution of the protein visualised in VMD, namely the protein opens up at frame ~5500. We noticed that the protein behaves in this way only in the mutated version and to better observe this phenomenon we calculated the difference between the contact map of the closed configuration and the one of the opened one. From the evolution in VMD we also noticed that the active site gets closed, probably because of the mutation. We compared with the evolution of the wild type and we noticed that in this case the active site does not behave in this way.

# Clustering and PCA
In the general analysis section we calculated the RMSD for the mt2_rep0 trajectory. The RMSD is only an indicator of the stability of the protein, then considering only this parameter we cannot be sure that system is at equilibrium. To have a better insight of the possible configuration changes we use the clustering method. With this procedure we aim to identify clusters for each frame. In each cluster collects the frames particularly near to each other.

![clustering-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/clustering/mt1r0.png)
We begin the clustering analysis from the RMSD calculated in the previous section and we introduce clusters. The points belonging to the same cluster represent configurations near to each other. To decide which frames are near it is necessary to introduce a threshold, on the difference between two RMSD values. In the graph we notice that the points belonging to the same cluster are not necessary subsequent values of the RMSD.   

![clusters_1](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_1.gif)
In this graph we represented the clusters for different values of the parameter t. For lower values of t the number of cluster increases.

![clusters_2](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_2.gif)
In this graph we change the reference frame in the RMSD calculation and we keep fixed the number of clusters. We pointed out each of the three clusters and we notice that some points belonging to the yellow cluster lie in the first part of the trajectory while the grat majority of them is at the end of the trajectory.

The system under study consists in a large number of molecules, then we have an high amount of data to analyse. To understand which variables contain the greater amount of information we apply the principal component analysis.

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/mt1.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/mt2.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/wt1.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/wt2.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/animations/pca.gif)

In the graph on the left are represented the clusters for the trajectory under study for the most important components. In both graphs each point represents a frame. We notice that many clusters are present, in particular a cluster with the initial frames and one with the final frames. The graph on the right represents all the components. We notice that the configurations of the points change when switching from a component to another.


# Pyinteraph
We have observed that during the trajectory,around frame 5000, the lower part of the protein enhances and at the same time the upper part moves too. We wondered if there are some correlations between these fluctuations, in particular we wanted to explore in detail what kind of interaction occurs between the residues involved.
We adressed this problem by means of Pyinteraph, a software designed to identify interaction networks. We managed to explore Hidrophobic and Salt Bridges interactions, while we found some problems with the H-Bonds interactions.
Before using Pyinteraph we removed the periodic boundary conditions and we checked that no large transitions were present in the evolution of the protein.

![pyinteraph.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pyinteraph/sb_hc.png)
In the graph above are represented two graphs with the salt bridges and the hydrophobic interactions between couples of residues. Two hydrophobic residues interact if the center of mass of the side chain of the two residues is found within 5 Å. Two charged groups interact if their distance is less than 2.5 Å. In this case the distance between residues is computed as the shortest distance between two of their atoms.

# Block Analysis
![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/mt1.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/mt2.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/wt1.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/wt2.png)

