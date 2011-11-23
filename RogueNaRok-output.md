RogueNaRok writes the results of the rogue taxon search into RogueNaRok_droppedRogues.runId. 
This file consists of the following columns:  
* **num**: iteration of the algorithm   
* **taxNum**: taxon number  
* **taxon**: taxon name (possibly more than one, for -s > 1)  
* **rawImprovement**: This is the accumulated support improvement in the consensus tree, if all taxa of the current iteration are pruned (*given* that all taxa of previous iterations are pruned as well). This value is ambiguous: 1.0 for instance could mean that either one bipartition with support 100% was recovered or that 2 bipartitions with each 50% were recover or that the support of 3 existing consensus bipartitions was improved by 33% each.   
* **RBIC**: The RBIC optimality for the reduced consensus tree, after pruning the taxa from the current iteration *and* all previous iterations.   
