The binding inside the database is made by the objects themselves (transactions, clusters and times). Therefore, a Cluster contain it's set of transactions and a Transaction contain it's set of clusters. This way, there is no loss (in time and preformance) when retrieving information from any Object binded in the database. Furthur more, there are many methods easing the retrieval.

> **Example** : instead of using `dataBase.getCluster(0).getTransactions()` (getting only the keys of a HashMap), we can use `database.getClusterTransactions(0)`

`Itemset` is an exception. `Itemset` only contains ids because everything else can be retrieved from `Base` or `clusterMatrix`.