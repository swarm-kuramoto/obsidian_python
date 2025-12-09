# [pandas.DataFrame.reset_index](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html#pandas-dataframe-reset-index "Permalink to this headline")

```text
DataFrame.reset_index(_level=None_, _*_, _drop=False_, _inplace=False_, _col_level=0_, _col_fill=''_, _allow_duplicates=_NoDefault.no_default_, _names=None_)
```

Reset the index, or a level of it.

Reset the index of the DataFrame, and use the default one instead. If the DataFrame has a MultiIndex, this method can remove one or more levels.

##### Parameters

**level** int, str, tuple, or list, default None

==Only remove the given levels from the index.== Removes all levels by default.

**drop** bool, default False

Do not try to insert index into dataframe columns. This resets the index to the default integer index.

**inplace** bool, default False

Whether to modify the DataFrame rather than creating a new one.

**col_level** int or str, default 0

If the columns have multiple levels, determines which level the labels are inserted into. By default it is inserted into the first level.

**col_fill** object, default ‘’

If the columns have multiple levels, determines how the other levels are named. If None then the index name is repeated.

**allow_duplicates** bool, optional, default lib.no_default

Allow duplicate column labels to be created.

New in version 1.5.0.

**names** int, str or 1-dimensional list, default None

Using the given string, rename the DataFrame column which contains the index data. If the DataFrame has a MultiIndex, this has to be a list or tuple with length equal to the number of levels.

New in version 1.5.0.

**Returns** DataFrame or None

DataFrame with the new index or None if `inplace=True`.

