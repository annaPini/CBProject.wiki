In this section, we aimed to deepen the analysis of some trajectory of interest. With hierarchical clustering and PCA of the trajectories' RMSD values, we find an interesting behaviour in $mt2_rep0$. For better understanding this phenomenon, we introduce a specialized version of the contact map analysis, abbreviated DCMD, were we calculate the difference between the contact map of different. We observe an interesting result at frame ~5500, which we then check in VMD and find out it is caused by the protein "opening up" momentarily. From the evolution in VMD we also noticed that the active site gets "closed" near the end of the trajectory, probably because of the mutation. We compared with the evolution of the wild type and we noticed that in this case the active site does not behave in this way.

# Hierarchical Clustering and PCA
In the general analysis section we calculated the RMSD for the trajectories. The RMSD is only an indicator of the stability of the protein, then considering only this parameter we cannot be sure that system is at equilibrium. To have a better insight of the possible configuration changes we use the hierarchical clustering method. With this procedure we aim to identify clusters for each frame, where each cluster collects the frames particularly near to each other (in terms of RMSD). We set the clustering linkage method as *ward* and the labelling criterion as *distance*.

![clustering-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/clustering/mt1r0.png)

We begin the clustering analysis by introducing clusters to the RMSD calculated in the previous section. Hopefully, the points belonging to the same cluster represent configurations near to each other. To decide which frames are near it is necessary to introduce a threshold, on the difference between two RMSD values. This is given by the $t value$ of the clustering method. However, in the graph we notice that the points belonging to the same cluster are not necessary subsequent values of the RMSD.   

![clusters_1](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_1.gif)
In this graph we represented the clusters for different values of the parameter t. For lower values of t the number of cluster increases.

![clusters_2](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_2.gif)
In this graph we change the reference frame in the RMSD calculation and we keep fixed the number of clusters. We highlighted each of the three clusters and we notice that some points belonging to the yellow cluster lie in the first part of the trajectory while the great majority of them is at the end of the trajectory.

The trajectories under study consist in a large number of particles and frames. Dealing with many degrees of freedom is challenging, so dimensionality reduction techniques such as PCA prove to be useful. These allows us to represent the system in a more comprensible way, which helps to understand how the datapoints (in our case, the frames) are distributed. Having said this, we applied PCA to the RMSD values to observe possible clusters in this other way.

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/mt1.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/mt2.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/wt1.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/wt2.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/animations/pca.gif)

In the graph on the left are represented the clusters for the trajectory under study for the most important components. In this graph each point represents a frame. We notice that many clusters are present, in particular a cluster with the initial frames and one with the final frames. 

The graph on the right represents the covariance between the components. Similar to other dynamic plots presented before, a row of the covariance matrix can be observed at a time by using the slider.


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

