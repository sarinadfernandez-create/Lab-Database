The core stuff that everything else builds on. ID prefix: `C1`.

---

## §C1.1 Types
- `int` — whole numbers: `5`, `-3`
- `float` — decimals: `3.14`, `1e-6`
- `str` — text: `"hello"`, `'1850'`
- `bool` — `True` / `False`
- `list` — ordered, mutable: `[1, 2, 3]`
- `tuple` — ordered, immutable: `(1, 2, 3)`
- `dict` — key:value pairs: `{"lat": 40, "lon": -75}`
- `None` — the absence of a value

Check a type: `type(x)`. Convert: `int("5")`, `str(5)`, `float("3.14")`.

> [!tip]
> **Years as strings in xarray.** `ds.sel(time=slice("1991", "2010"))` uses strings, not ints.

## §C1.2 Operators
Arithmetic: `+ - * /` plus `//` (floor div), `%` (modulo), `**` (power).

Comparison: `== != < > <= >=`. Note `==` not `=`.

Logical: `and`, `or`, `not`.

Membership: `in`, `not in`. e.g. `"lev" in ds.coords`.

## §C1.3 Variables & assignment

```python
x = 5
lat, lon = 40, -75   # tuple unpacking
```

Names: snake_case (`mean_temp`), not `MeanTemp`. Constants in caps (`SECONDS_PER_YEAR = 31536000`).

## §C1.4 Arrays (lists for now)
Python's built-in array is a `list`. For numbers you'll mostly use **numpy arrays** instead (see §C2), but lists are fine for short collections.

```python
months = ['Jan', 'Feb', 'Mar']
months[0]        # 'Jan' — zero-indexed
months[-1]       # 'Mar' — negative = from end
months[0:2]      # ['Jan', 'Feb'] — slicing, end-exclusive
months.append('Apr')
len(months)
```

## §C1.5 Conditionals
```python
if x > 0:
    ...
elif x == 0:
    ...
else:
    ...
```
Indentation is the syntax. 4 spaces, not tabs.

## §C1.6 Loops

`for` loop iterates over anything you can step through:
```python
for var in var_names:
    print(var)
```

`while` loop runs until a condition is false:
```python
while i < 10:
    i += 1
```

`range(n)` gives `0, 1, ..., n-1`. `range(a, b)` gives `a` to `b-1`. `enumerate(x)` gives `(index, value)` pairs.

`break` exits the loop; `continue` skips to next iteration.

## §C1.7 Functions
```python
def celsius_to_kelvin(t_c):
    """Convert Celsius to Kelvin."""
    return t_c + 273.15
```

Docstring (the `"""..."""`) is good practice. Default args: `def f(x, scale=1.0):`.

## §C1.8 Importing
```python
# must import any packages you want to use
import numpy as np                # the whole package, aliased
import matplotlib.pyplot as plt
from scipy.signal import detrend  # just one thing
```

## §C1.9 Comments & docstrings
```python
# single line
x = 5  # inline

"""
multi-line, usually at the top of a file or function.
Irina's notebooks lean on these heavily — match that style.
"""
```

## §C1.10 Common gotchas
- `=` assigns, `==` compares.
- Indentation matters. 4 spaces.
- Python is 0-indexed.
- `list_b = list_a` does NOT copy. Both names point to the same list. Use `list_a.copy()` or `list_a[:]` to copy.
- Integer division: `5 / 2 == 2.5`, but `5 // 2 == 2`.

---

## §C1.11 Snippet: the basics together
```python
# Convert a list of monthly temperatures (°C) to Kelvin,
# count how many are above freezing, and print results.

import numpy as np

# Data: 12 monthly mean temps for a hypothetical city (°C)
temps_c = [-5, -3, 1, 7, 13, 18, 22, 21, 16, 9, 3, -2]

def c_to_k(t):
    """Celsius -> Kelvin."""
    return t + 273.15

# Build a parallel list in Kelvin and count freezing months
temps_k = []
above_freezing = 0

for i, t in enumerate(temps_c):
    temps_k.append(c_to_k(t))
    if t > 0:
        above_freezing += 1

print(f"Annual mean: {np.mean(temps_c):.1f} °C")
print(f"Months above 0 °C: {above_freezing}/12")
print(f"Coldest month: index {temps_c.index(min(temps_c))}, T = {min(temps_c)} °C")

# Loop in another flavor: while
year = 1850
while year < 1855:
    print(year)
    year += 1
```
