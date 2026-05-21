# 04 Pandas

For **tabular data** (rows and columns, like a spreadsheet). For the lab's main n-dimensional climate data, use [[03 xarray]] — pandas can't handle netCDF or labeled multi-d arrays well. But for csvs, station data, time-series tables, indices (ENSO, NAO), and quick exploration, pandas is the right tool. ID prefix: `C4`. Always imported as `pd`.

> [!tip]
> **On polars:** polars is faster than pandas for big tabular data, but it doesn't replace xarray for climate work. The lab uses xarray for the heavy lifting and pandas occasionally — that ecosystem fit is more important than raw speed. Skip polars for now.

---

## §C4.1 Two main objects

- **Series** — 1D labeled array (like one column).
- **DataFrame** — 2D table with row and column labels (like a sheet).

## §C4.2 Reading data

```python
import pandas as pd

df = pd.read_csv('data.csv')
df = pd.read_csv('data.csv', parse_dates=['date'])  # auto-parse a date column
df = pd.read_excel('file.xlsx')
```

## §C4.3 Inspect

```python
df.head()           # first 5 rows
df.tail(10)         # last 10
df.shape            # (rows, cols)
df.columns          # column names
df.dtypes           # types per column
df.describe()       # summary stats
df.info()           # types + non-null counts
```

## §C4.4 Selecting

```python
df['temp']             # one column -> Series
df[['temp', 'lat']]    # multiple columns -> DataFrame
df.iloc[0]             # first row by position
df.iloc[0:5, 0:2]      # rows 0-4, cols 0-1
df.loc[df['temp'] > 20]   # rows where temp > 20
```

## §C4.5 Common ops

```python
df['temp'].mean()
df['temp'].std()
df['temp_k'] = df['temp_c'] + 273.15       # new column
df.groupby('year')['temp'].mean()          # like sql group by
df.sort_values('temp', ascending=False)
df.dropna()                                # drop rows with NaN
df.fillna(0)                               # fill NaN with 0
```

## §C4.6 Time series

If the index is a `DatetimeIndex`:

```python
df = df.set_index('date')
df.loc['1998-01':'1998-12']                # date range
df.resample('Y').mean()                    # annual means from monthly
df.resample('M').mean()                    # monthly from daily
```

## §C4.7 Pandas <-> xarray

```python
da.to_pandas()         # 1D or 2D DataArray -> Series or DataFrame
df.to_xarray()         # DataFrame -> Dataset
```

Handy when you have e.g. an ENSO index as a csv and want to align it with a netCDF.

## §C4.8 Common gotchas

- `df['col']` returns a Series; `df[['col']]` returns a 1-column DataFrame. Different things.
- Chained assignment (`df[df.x > 0]['y'] = 5`) silently fails. Use `df.loc[df.x > 0, 'y'] = 5`.
- Dates: if dates come in as strings, use `parse_dates=` on read or `pd.to_datetime()` after.

---

## §C4.9 Snippet

```python
import pandas as pd

# Read a CSV of monthly station temperatures
df = pd.read_csv('station_temps.csv', parse_dates=['date'])
df = df.set_index('date')

# Annual means
annual = df.resample('Y').mean()

# Anomalies vs 1991-2010 climatology
clim = df.loc['1991':'2010'].mean()
df['anom'] = df['temp'] - clim['temp']

# Top 5 warmest months
print(df.nlargest(5, 'anom'))
```
