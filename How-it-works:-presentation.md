See related pages for more in depth explanations. Here is presented how everything is linked together.

### Input

The relation between `Transaction`s and `Cluster`s as well as for the relation between `Cluster`s and `Time`s are defined in a file.

A working example can be found in the `assets` folder.

### Database

The `Database` contain all the relations bindings. From there every object is binded and can be retrieved by it's id or binding. 

### Detectors

#### `SingleDetector`

Can generate a `Pattern`s from a single `Itemset`.

#### `MultiDetector`

Need all the found `Itemset`s to detect `Pattern`s.

### Solver

The `Solver` does all the job of using the database, the algorithms (ItemsetFinder and BlockMerger) and the detectors to produce an output.

### ItemsetFinder

Find the itemsets of a `Block`.

### BlockMerger

Merge blocks (and therefore `Itemset`s). 

eg: today `Block` and tomorrow `Block`.

### Output

The Output is a json file used in https://github.com/jGetMove/GetD3ed to display the patterns graphically.