This wiki will use a lot of words which have here a specific meaning.

`Transaction` is an object.  
`Cluster` refers as set of `Transaction`s.  
`Time` is **when** the `Cluster` is (it can't be at two different `Time`s).

> **Example** : if you consider a group of people in a restaurant at 12am. The `Transaction` is a person, the `Cluster` is the restaurant and the `Time` is 12am (it becomes restaurant1 if it's 1pm : not the same `Cluster`).
>
> _Note_ : a `Transaction` can be in multiple `Cluster`s at the same time (the bar of the restaurant can be a `Cluster`).

`Itemset` is defined by a set of `Transaction`s across `Cluster`s (and therefore `Time`s).

> **Example** : if we take some of the people from the restaurant that, after eating, go home. This is an `Itemset`. They will travel from the `Cluster` restaurant to the `Cluster` home.
>
> _Note_  : an `Itemset` doesn't necessarily contain all the `Transaction`s of a `Cluster`.  
> _Note2_ : an `Itemset` can't contain two `Cluster`s on the same `Time`. 

`Block` is a set of `Time`s. Today is a `Block`.

`Pattern` is a way to group behaviors of `Transaction`s across `Cluster`s (an `Itemset` is a `Pattern`).

## Additionnal information

Contained in : `>`  
`Transaction`(s) > `Cluster`(s) > `Time`(s) > `Block`(s)

> _Note_ : the wiki often refers as `Transaction`s' `Cluster`s even if it's basically `Cluster`s containing the `Transaction`.  
> It's also the case for `Time`s, `Block`s and `Cluster`s too.  
> Please forgive me for being lazy at correctly explaining things.

> **Important** : `Transaction` and `Cluster` id begin at `0` and the `Time` id at `1`.

