The solver has 3 main methods : 

1. `findItemsets` which uses `ItemsetsFinder`
1. `mergeBlocks` which uses `BlockMerger`
1. `detectPatterns` which iterates over `Generators` and bundles the found pattern as a result

Depending on the given blockSize it creates Blocks.