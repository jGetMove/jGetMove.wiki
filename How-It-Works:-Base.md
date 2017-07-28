This class defines the database, it serves as a reference for the algorithm.
It is usually initialized once before lauching ItemsetsFinder.
It is also used to represent a `Block`.

It's backed up by `HashMap`s to store the data and TreeSet to store the id (for them to be sorted).

The stored data is: 
- Transactions
- Clusters
- Time
