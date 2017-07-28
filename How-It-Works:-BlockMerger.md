BlockMerger have been created to answer to a basic and simple problem. When the data to analyse is too big, you need to find a way to divide it. That's why blocks exist. To enable a way to divide and save parts of the solution and be able to merge them all together.

To merge two blocs between them, we need to change the point of view of how we see blocks. Once created an itemset is within a block and contain Transaction. So in a way, it's quiet the same as a Cluster if we consider a Block as a Time.

So we need to make an equivalence rule to be able to "transform" itemset to clusters and vice versa, idem for blocks and times.

Once done, we can't simply apply ItemsetsFinder on it. Because we don't have the relation between itemsetclusterized and it's cluster anymore. 

When in ItemsetFinder, we needed to detect when the transactions were englobed, what we need to find now are the one that englobes the transactions the best. The "bestEnglober" is the one who has the least transactions while containing the one we have. Once we have the bestEnglober for each time. 

To make it simple for each itemsetclusterized, there are maximum one itemsetclusterized per time(block).

> _Note_ : it's because all the itemsets of a block are found, so if we found more than one, then that must mean that not all the itemsets were detected. that's why we also don't need to merge itemsets that are on the same time.
> It's possible that there is no bestEnglober.

Once we found all the "supersets" (itemsets to merge together). We use the equivalence table to retrieve the data of the itemset and use it to create an itemset from the data in supersets (we basically merge itemsets together, now that we know which merge with which).