# Series

`Series` is a one-dimensional labeled array capable of holding any data type (integers, strings, floating point numbers, Python objects, etc.).

```
s = pd.Series(data, index=index)
```
The `data` can be many different things:
- a Python dict
  
- an ndarray
  
- a scalar value

The passed **index** is a list of axis labels.

`Series` acts very similarly to a `ndarray` and is a valid argument to most NumPy functions.

---

> [!NOTE]
> If you need an _actual_ ndarray, then use `Series.to_numpy()`.
> 
> If you need the actual array backing a `Series`, use `Series.array`.

---
