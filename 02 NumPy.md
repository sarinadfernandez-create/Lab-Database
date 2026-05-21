# 02 NumPy

The numerical foundation. **xarray is built on numpy**, so everything here applies one layer deeper. ID prefix: `C2`. Always imported as `np`.

---

## §C2.1 Why arrays not lists

A list of a million numbers is slow. A numpy `array` (a.k.a. `ndarray`) is fast, vectorized, and has a `shape`. Most numeric ops on arrays apply **element-wise**.

```python
import numpy as np
a = np.array([1, 2, 3])
a * 2          # array([2, 4, 6]) — no loop
```

## §C2.2 Creating arrays

```python
np.array([1, 2, 3])           # from a list
np.zeros((3, 4))              # 3x4 of zeros
np.ones(5)                    # 5 ones
np.arange(1, 13)              # 1..12 (end exclusive)
np.linspace(-2, 33, 81)       # 81 evenly spaced points
np.full((2, 2), np.nan)       # filled with NaN
```

## §C2.3 Shape & dimensions

```python
a.shape       # tuple of dim sizes, e.g. (180, 360)
a.ndim        # number of dimensions
a.size        # total number of elements
a.dtype       # data type (float64, int32, etc)
a.reshape((360, 180))         # reshape (must match total size)
```

A 2D climate map might be `(lat, lon) = (180, 360)`. A 3D field is `(time, lat, lon)`.

## §C2.4 Indexing & slicing

```python
a[0]                # first element
a[-1]               # last
a[0:5]              # first 5
a[:, 0]             # 2D: all rows, first column
a[10:20, 30:40]     # 2D slice
a[a > 0]            # boolean indexing — keep positive values
```

## §C2.5 Math & reductions

Element-wise: `+ - * /` work between arrays of compatible shape. Broadcasting handles the rest (e.g. multiplying an array by a scalar).

Reductions collapse a dimension:

```python
np.mean(a)               # mean of all elements
np.mean(a, axis=0)       # mean along axis 0 (collapses rows)
np.std(a, axis=0)        # standard deviation
np.sum(a)
np.min(a), np.max(a)
```

## §C2.6 NaN-aware reductions

Climate data is full of NaNs (missing data, masked land, etc). Plain `np.mean` returns NaN if **any** input is NaN. Use the `nan*` variants:

```python
np.nanmean(a)
np.nanstd(a)
np.nanmin(a), np.nanmax(a)
```

> [!warning]
> `np.mean` vs `np.nanmean` is one of the easiest bugs to hit. If your map shows huge swaths of white where the ocean should be — it's NaN propagation.

## §C2.7 Useful math

```python
np.sqrt(a), np.exp(a), np.log(a)
np.sin(a), np.cos(a)
np.abs(a)
np.round(a, 2)                # to 2 decimals
np.floor(a), np.ceil(a)
np.where(a > 0, a, 0)         # like an inline if-else (vectorized)
```

## §C2.8 Linear algebra (peek; see §M2)

```python
A @ B                       # matrix multiply (or np.matmul)
np.linalg.inv(A)            # inverse
np.linalg.det(A)            # determinant
np.linalg.solve(A, b)       # solve A x = b (preferred over inv(A) @ b)
np.linalg.eig(A)            # eigenvalues, eigenvectors
np.cov(M, rowvar=False)     # covariance matrix (see §M4.8)
np.corrcoef(M, rowvar=False)# correlation matrix
```

> [!warning]
> `np.cov` and `np.corrcoef` default to **rows = variables, columns = observations**. If your data is the other way around (the usual case — rows = time, columns = variables), pass `rowvar=False`.

## §C2.9 Random (for testing)

```python
np.random.seed(42)
np.random.normal(0, 1, size=(100,))
```

## §C2.10 Type/shape gotchas

- `np.array([1, 2, 3]).dtype` is `int64`. Adding `0.5` to it returns float. Multiplying by `1.0` if you want to force float.
- Shape mismatches throw `ValueError`. Use `print(a.shape)` early and often when debugging.
- `axis=0` vs `axis=1`: `axis=0` collapses **rows** (you get a per-column result). Confusing the first 10 times. Just print the shape after.

---

## §C2.11 Snippet: everything together

```python
import numpy as np

# Simulate 70 years of monthly temperatures (°C) for one location
np.random.seed(0)
n_years = 70
n_months = n_years * 12
t = 15 + 8 * np.sin(np.arange(n_months) * 2 * np.pi / 12)  # seasonal cycle
t += np.random.normal(0, 1.5, n_months)                     # noise
t += np.linspace(0, 1.2, n_months)                          # warming trend

# Toss in some missing data
t[100:110] = np.nan

print("Shape:", t.shape, "| dtype:", t.dtype)

# Reduce: mean & std ignoring NaNs
print(f"Mean: {np.nanmean(t):.2f} °C")
print(f"Std:  {np.nanstd(t):.2f} °C")

# Reshape monthly -> (year, month) so we can do per-month climatology
t_2d = t.reshape(n_years, 12)
print("Reshaped:", t_2d.shape)

# Climatology: per-month mean across years (axis=0 collapses years)
climatology = np.nanmean(t_2d, axis=0)
print("Climatology (12 months):", np.round(climatology, 1))

# Anomaly: subtract the climatology from each year
# Broadcasting handles (70, 12) - (12,) automatically
anom = t_2d - climatology
print("Anomaly shape:", anom.shape, "| max anomaly:", np.nanmax(anom))

# Boolean masking: how many months were anomalously warm (>+1°C)?
print(f"Warm-anomaly months: {np.sum(anom > 1)}")
```

See §M4 for the math behind climatology/anomaly, and §C3.7 for the xarray way (which is much shorter).
