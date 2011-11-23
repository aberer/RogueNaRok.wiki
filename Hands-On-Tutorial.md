This page provides step-by-step instructions on how to run RogueNaRok (RNR) and programs delivered with this package. It assumes, you correctly [installed](https://github.com/aberer/RogueNaRok/wiki/FAQ:-RogueNaRok) RoguNaRok. 

1. **Download** this test [dataset](https://github.com/downloads/aberer/RogueNaRok/data.zip) and unzip it into your RNR folder. It contains 1000 bootstrap trees (\*.bs) and a maximum likelihood estimate tree (\*.tre)  for an alignment with 150 taxa and an alignment with 2000 taxa. The files are in Newick format as output by [RAxML](https://github.com/stamatak/standard-RAxML). 

2. **Basic analysis**: Without any options provided, RNR identifies rogues that (if removed) improve the support in a majority rule (MR) consensus tree. Let's examine the output:  
    ./RogueNaRok -i data/150 -n runId  
Initially, RNR states *(initScore = 0.570381, numBip=4183)*, that is, all in all there 4183 bipartitions in the tree set and the MR consensus tree has an RBIC of 57%. This means that the initial consensus tree has 57% of the total support that would be possible in a fully bifurcated consensus where each edge has support 
=