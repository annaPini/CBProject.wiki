- Choosing the trajectory of interest and explaining why
    - Clustering to better justify the conformation families as observed in the RMSD map
    - PCA to compare with clustering

- Picking the frames of interest with RMSD
    - GIF of protein opening up at frame ~5500 (vs wild type analogous) [observation 1]
    - Compare cmap when protein is open vs when it's closed

- Observation of active site getting closed [observation 2]
    - VMD gifs of 3 different visualizations of the same region near the active site (closes up because of the mutation) (comparison with wt)
    - Example of using WAD to compare frames when it's open vs when it's closed (frame 0 vs frame 5000)
        - WAD vs analogous methods

- Pyinteraph to try to explain either of these observations [1,2]

In this section we analyse in detail the dynamics of the mt2_rep0 trajectory, because we noticed a particular behaviour in the evolution of the protein visualised in VMD, namely the protein opens up at frame ~5500. We noticed that the protein behaves in this way only in the mutated version and to better observe this phenomenon we calculated the difference between the contact map of the closed configuration and the one of the opened one. From the evolution in VMD we also noticed that the active site gets closed, probably because of the mutation. We compared with the evolution of the wild type and we noticed that in this case the active site does not behave in this way.

# Clustering and PCA
In the general analysis section we calculated the RMSD for the mt2_rep0 trajectory. The RMSD is only an indicator of the stability of the protein, then considering only this parameter we cannot be sure that system is at equilibrium. To have a better insight of the possible configuration changes we use the clustering method. With this procedure we aim to divide the frames into clusters, in each cluster being the frames particularly near toeach other.

![clustering-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/clustering/mt1r0.png)

![clusters_1](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_1.gif)

![clusters_2](https://github.com/annaPini/CBProject/blob/main/report/animations/clusters_2.gif)

The system under study consists in a large number of molecules, then we have an high amount of data to analyse. To understand which variables contain the greater amount of information we apply the principal component analysis.

caption PCA: In the graph on the left are represented the clusters for the trajectory under study for the most important components. In both graphs each point represents a frame. We notice that many clusters are present, in particular a cluster with the initial frames and one with the final frames. The graph on the right represents all the components. We notice that the configurations of the points change when switching from a component to another.

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pca/mt1.png)

![pca-mt1r0.png](https://github.com/annaPini/CBProject/blob/main/report/animations/pca.gif)


# Pyinteraph
We have observed that during the trajectory,around frame 5000, the lower part of the protein enhances and at the same time the upper part moves too. We wondered if there are some correlations between these fluctuations, in particular we wanted to explore in detail what kind of interaction occurs between the residues involved.
We adressed this problem by means of Pyinteraph, a software designed to identify interaction networks. We managed to explore Hidrophobic and Salt Bridges interactions, while we found some problems with the H-Bonds interactions.
Before using Pyinteraph we removed the periodic boundary conditions and we checked that no large transitions were present in the evolution of the protein.

![pyinteraph.png](https://github.com/annaPini/CBProject/blob/main/report/figures/pyinteraph/sb_hc.png)


# Block Analysis
![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/mt1.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/mt2.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/wt1.png)

![bse/mt2.png](https://github.com/annaPini/CBProject/blob/main/report/figures/bse/wt2.png)

