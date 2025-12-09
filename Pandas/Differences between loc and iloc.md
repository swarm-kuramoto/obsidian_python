![[Pasted image 20230306191442.png]]

The main distinction between `loc` and `iloc` is:

1. `loc` is label-based, which means that you have to specify rows and columns based on their row and column **labels**.
2. `iloc` is integer position-based, so you have to specify rows and columns by their **integer position values** (0-based integer position).

`.loc` is primarily label based, but may also be used with a boolean array.`.loc` will raise **KeyError** when the items are not found.

– A single label, e.g. 5 or 'a' (Note that 5 is interpreted as a label of the index. This use is not an integer position along the index.).  

– A list or array of labels ['a', 'b', 'c']. 

– A slice object with labels ’a’:’f’ (Note that contrary to usual Python slices, both the start and the stop are included, when present in the index!)  

– A boolean array (any NA values will be treated as False). 

– A callable function with one argument (the calling Series or DataFrame) and that returns valid output for indexing (one of the above).