They are 3 Classes used to store all the data.

Each of them are used for a specific case.

`DataBase` and `Base` are called "static databases" because the content is not supposed to change once initialized.
The data used by the application is usually very big so operation on the full database is very expensive. That's why `ClusterMatrix` was created. It allows "heavy" operations by restraining to only the necessary data. It is also made to be used and changed so it is quite fast.

## Base

This class defines the database, it serves as a reference for the algorithm.
It is usually initialized once before lauching ItemsetsFinder.
It is also used to represent a `Block`.

It's backed up by `HashMap`s to store the data and TreeSet to store the id (for them to be sorted).

The stored data is: 
- Transactions
- Clusters
- Time

## DataBase

This is an extension of Base, allows to import the data from files (parsing and binding all of it).

## ClusterMatrix

Is made to be dynamically changed. The goal is to minimize the informations to keep only the necessary ones.
The main fuction is : `ClusterMatrix::optimizeMatrix` which simplifies it to keep only the clusters relative to a set of transactions (keeps only the cluster which contain any transaction of the set).