`BlockMerger` have been created to answer to a basic and simple problem. When the data to analyse is too big, you need to find a way to divide it. That's why blocks exists. To enable a way to divide and save parts of the solution and be able to merge them all together.

To merge two `Blocs` between them, we need to change the point of view of how we see it. Once created an `Itemset` is in a `Block` and has `Transactions`. So in a way, it's the same as a `Cluster` if we consider a `Block` as a `Time`.

So we need to make an equivalence rule to be able to "transform" `Itemsets` to `Clusters` and vice versa, idem for `Blocks` and `Times`.

Once done, we can't simply apply `ItemsetsFinder` on it. Because we don't have the relation between `transformedItemset` and it's `Clusters` anymore. 

When in `ItemsetsFinder`, we needed to detect what `Clusters` englobed the `Transactions`. What we need to find now are the one that englobes the `Transactions` the best. The `bestEnglober` is the one who has the least `Transactions` while containing the one we have.  

To make it simple for each `transformedItemset`, there is maximum one another `transformedItemset` per `Time`(`Block`).

> _Note_: it's because all the `Itemsets` of a `Block` are found, so if we found more than one `transformedItemset`, then that must mean that not all the itemsets were found. That's also why we don't need to merge itemsets that are on the same time.

> _Note2_: It's possible that there is no bestEnglober.

> _Note3_: the equivalence setup and merging are not done by `BlockMerger` but by `Solver`, it's here for concision and to help understanding the logic.

Once we found all the `supersets` (itemsets to merge together). We use the equivalence table to retrieve the data of the `Itemset` and use it to create an `Itemset` from the data in `Supersets` (we basically merge itemsets together, now that we know which merge with which).