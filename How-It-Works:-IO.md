The i/o are managed by two classes : `Input` and `Output`. They wrap `BufferedReader` and `BufferedWriter`. [src](https://github.com/jGetMove/jGetMove/tree/master/src/fr/jgetmove/jgetmove/io)

The relation between `Transaction`s and `Cluster`s as well as for the relation between `Cluster`s and `Time`s are defined in a file.

A working example can be found in the `assets` folder.

#### `Transaction`s and `Cluster`s
For `Transaction`s and `Cluster`s the file structure is: 
- the **line number of the file** is the `Transaction`'s id
- the **content on the line** are the `Cluster`s of the `Transaction`.

> **Standart notation**
>
>     transactionId| [clusterId ...]
>
> **Example**
>
>     0 2 4
>     1 3 5
>
> there are 2 `Transaction`s and 6 `Cluster`s

####  `Time`s and `Cluster`s

- the **first number** is the `Time`'s id
- the **second number** is the `Cluster`s id.

> **Standart notation**
>
>     [timeId clusterId]
>
> **Example**
>
>     1 0
>     1 1
>     2 2
>     2 3
>     3 4
>     3 5
>
> there are 3 `Time`s and 6 `Cluster`s