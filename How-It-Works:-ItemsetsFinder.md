To find Itemsets, `OptimizedItemsetsFinder` will iterate over all the cluster of the `Base`.

The algorithm work this way :
```
foreach cluster in Base
   leave only the transactions related to this cluster (`ClusterMatrix::optimizeMatrix`)
   check if this set of transaction is not in any precedent itemset
   
   # we try to find and expand futureitemset
   foreach cluster' placed after cluster (including cluster)
      if the transactions of cluster' are the same as any in precedent itemsets 
          : go to next cluster'

      if the transactions of cluster' are the same as an already saved futureitemset
          : add cluster' to the saved futureitemset
      else: add cluster' and it's transaction as a futureitemset
      #this way, we detect new futureitemsets and expand existing futureitemset
   
   # a set of transactions can be contained in another one so we need to check that
   foreach futureitemset
       if it's transactions has an englobing set
           : add the clusters of the englobing set

   # now we make sure that an itemset doesn't have two clusters of the same Time
   foreach futureitemset
       TreeToPaths
       foreach path created
           save futureItemset as an itemset
```

It produces an array of itemsets which can be used directy while detecting patterns or when merging blocks