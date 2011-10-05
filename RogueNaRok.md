RogueNaRok is an algorithm for the identification of rogue taxa in a tree set.

== How do I install it?  
Download the code and run the "make" command.  
For a parallel version of the RogueNaRok algorithm, use "make mode=parallel". Note that, the parallel version requires the pthreads-library. 
Running one of the programs without arguments will trigger the help message. 

== What are Rogue Taxa? 



== What are specific features of your implementation/ algorithm? 

== What programs does the suite comprise? 
* RogueNaRok: our algorithm with various variations  
* rnr-tii: the taxonomic instability index as known from Mesquite by Maddison. 
* rnr-lsi: the leaf stability index (all three measures for UNROOTED trees) by Thorley. 
* rnr-prune: a simple program to prune a tree collection and/or a single ML tree
* rnr-mast: computes a unrooted maximum agreement subtree of a tree set. 

== What is the meaning of the name? 
The name is an allusion to Ragnarok, the twilight/doom of the Norse gods. In mythology, a renewed and fertile world emerges from the catastrophe. This aspect reflects our hope that phylogenies pruned from rogues as suggested by our algorithm are more informative than before. 