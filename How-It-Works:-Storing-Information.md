They are 3 Classes used to store all the data.

Each of them are used for a specific case.

`DataBase` and `Base` are called "static databases" because the content is not supposed to change once initialized.
The data used by the application is usually very big so operation on the full database is very expensive. That's why `ClusterMatrix` was created. It allows "heavy" operations by restraining to only the necessary data. It is also made to be used and changed so it is quite fast.