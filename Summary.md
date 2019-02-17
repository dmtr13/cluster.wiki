* Aim: To investigate possible new pathways based on expression values.  
* What has been done so far:  
    + Created scripts (as explained [here](https://github.com/dmtr13/cluster/tree/master/bin) - may not be fully commented) that:
        - Parse through HPA & GTEx data and generate a uniform, tabular layout of each for metrics calculation.  
        - Calculate the pairwise (by gene, across all tissues, e.g. geneA in 37tissues X geneB in 37tissues) metrics. Metrics include Relative-Euclidean (please ask Erik for explanations), Euclidean, Mass-Distance, Manhattan and Pearson-Partial Correlation.  
        - Prepare the output of the step above for MCL. At this stage, pruning can also be done (default bottom90% - as previous runs without pruning always resulted in 1 huge cluster), and  
        - After running MCL, calculates the Jaccard index between each detected cluster and KEGG pathways.  
    + The results of these indexing can be seen [here](https://github.com/dmtr13/cluster/blob/master/Results/MCL_Output.ipynb).  
    + There is still some ideas based on the last meeting that could be investigated further, please see logbook/wiki dated 2019.09.13.  
* Technical note: Parallel processing was enabled for the pairwise metric calculation. On a sufficiently powerful computer (e.g. 8-core, 32GB RAM) each metric for HPA takes about 10-15 minutes.