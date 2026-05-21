# 03 xarray

The lab's workhorse for climate data. **xarray = numpy with labels**. Instead of remembering "axis 0 is time, axis 1 is lat", you just write `.mean(dim='time')`. Built for [[netCDF]] files, which is the standard climate data format. ID prefix: `C3`. Always imported as `xr`.

> [!tip]
> If you're coming from [[Pandas]]: xarray is like pandas for n-dimensional data. A `Dataset` ≈ a DataFrame; a `DataArray` ≈ a Series.

---

## §C3.1 Two main objects

- **DataArray** — one labeled n-d array (e.g. just sea surface temperature).
- **Dataset** — a dict-like collection of DataArrays sharing coordinates (e.g. `tos`, `sos`, `mlotst` together).

Each has:
- **dims** — names of axes: `('time', 'lat', 'lon')`
- **coords** — the actual coordinate values (e.g. the array of latitudes)
- **attrs** — metadata dictionary (units, long_name, etc.)

## §C3.2 Opening files

```python
import xarray as xr

ds = xr.open_dataset(path)           # one file
ds = xr.open_mfdataset(path)         # one OR many files (glob patterns OK)
ds                                    # display the dataset summary
```

> [!tip]
> Use `open_mfdataset` by default — it works on single files too and gives you flexibility later.

Inspect:
```python
ds.variables       # all variables
ds['tos']          # access one variable -> DataArray
ds['tos'].attrs    # see units, etc
ds['tos'].values   # extract as raw numpy array (loses labels!)
```

## §C3.3 Selecting by label: `.sel`

This is xarray's superpower. Select by coordinate value, not index.

```python
ds.sel(time=slice('1991', '2010'))         # date range
ds.sel(lat=slice(45, 50), lon=slice(210, 220))   # a lat/lon box
ds.sel(time='1998-01')                     # specific month
```

Note: `slice('1991', '2010')` is **inclusive on both ends** for time strings — different from python list slicing.

## §C3.4 Selecting by index: `.isel`

For when you want the *n-th* thing:

```python
ds.isel(lev=0)        # first depth level (surface)
ds.isel(time=-1)      # last time step
```

> [!warning]
> **Always check coord names first.** Depth might be `lev`, `lev_partial`, `depth`, `z`. Time might be `time` or `Time`. Look at `ds.coords` before writing `.isel`.

## §C3.5 Reducing dimensions

Reductions take a `dim=` argument (instead of numpy's `axis=`):

```python
ds['tos'].mean(dim='time', skipna=True)            # collapse time -> 2D map
ds['tos'].mean(dim=['lat', 'lon'])                 # spatial avg -> time series
ds['tos'].std(dim='time')
ds['tos'].min(), ds['tos'].max()
```

`skipna=True` ignores NaNs (you almost always want this, see §C2.6).

## §C3.6 Math just works

```python
anomaly = ds['tos'] - ds['tos'].mean(dim='time')    # broadcasting by name
warming = ds_present['tos'] - ds_past['tos']
```

xarray aligns by coordinate name. You don't need to think about axis order.

## §C3.7 Climatology with groupby

A climatology is the per-month average across years (see §S1.5, §M4.3). In numpy this needs a reshape. In xarray, one line:

```python
climatology = ds['tos'].groupby('time.month').mean('time')
# shape: (12, lat, lon)
```

Other groupby keys: `time.year`, `time.season`, `time.dayofyear`.

To get anomalies (each timestep minus its month's climatology):
```python
anom = ds['tos'].groupby('time.month') - climatology
```

## §C3.8 Unit conversions

CMIP6 output is in SI units that are often not what you want for plotting. Common conversions (see also [[Conventions]]):

| Variable | Saved as | Want | Multiply by |
|---|---|---|---|
| `phyc`, `phydiat`, `zooc` | mol/m³ | mg C/m³ | `* 12 * 1000` |
| `chl` | kg/m³ | mg/m³ | `* 1e6` |
| `intpp`, `epc100` | mol/m²/s | mol/m²/yr | `* 31536000` |
| `fgco2` | kg CO₂/m²/s | g C/m²/yr | `* 1000 * 31536000 / (44/12)` |
| `spco2` | Pa | ppm | `* 1000 / 101.325` |
| `no3`, `si`, `dfe` | mol/m³ | mmol/m³ | `* 1000` |
| tos | K | °C | `- 273.15` (sometimes already °C — check!) |

## §C3.9 To numpy when needed

Some operations (esp. plotting with `ax.contourf`) want a raw numpy array:

```python
arr = ds['tos'].values    # numpy ndarray, labels gone
lon = ds_mean.lon         # still a DataArray
lon_arr = ds_mean.lon.values  # numpy
```

## §C3.10 Combining datasets

```python
xr.concat([ds1, ds2], dim='time')     # stack along a dimension
xr.merge([ds1, ds2])                   # combine variables sharing coords
```

## §C3.11 Saving

```python
ds.to_netcdf('output.nc')
```

## §C3.12 Common gotchas

- Coordinate names vary (`lev` vs `lev_partial`, `lat` vs `latitude`). Print `ds` first.
- Longitude in `0–360` vs `-180–180`. CMIP6 grids are usually `0–360`. To plot centered on the Pacific: see §C5.4.
- `ds.sel(time=slice(...))` with strings, not int years.
- Lazy loading: `open_mfdataset` doesn't actually read the data until you reduce or call `.values`. If a call hangs, that's why.
- `skipna=True` defaults to True in newer xarray but be explicit. Older notebooks use `skipna=1` (same thing, 1 is truthy).

---

## §C3.13 Snippet: a full workflow

This is the basic move that ~every analysis starts with.

```python
import xarray as xr
import numpy as np

# 1. Open
path = '/glade/.../tos_Omon_CESM2_historical_r1i1p1f1_gr_185001-201412.nc'
ds = xr.open_mfdataset(path)

# 2. Inspect
print(ds)
print("Coords:", list(ds.coords))
print("Units:", ds['tos'].attrs.get('units'))

# 3. Subset to the 'present' period (1991–2010) and a region
ds = ds.sel(time=slice('1991', '2010'))
ds_box = ds.sel(lat=slice(45, 50), lon=slice(210, 220))  # Station PAPA

# 4. Reduce to a seasonal cycle (12 values, one per month)
seasonal = (ds_box['tos']
            .groupby('time.month')
            .mean('time', skipna=True)
            .mean(dim=['lat', 'lon']))   # spatial avg too
print("Seasonal cycle shape:", seasonal.shape)  # (12,)

# 5. Map (collapse time, keep lat/lon)
sst_map = ds['tos'].mean(dim='time', skipna=True)
print("Map shape:", sst_map.shape)        # (lat, lon)

# 6. Anomaly: every month minus its climatology
clim = ds['tos'].groupby('time.month').mean('time')
anom = ds['tos'].groupby('time.month') - clim
print("Anomaly shape:", anom.shape)       # (time, lat, lon)
```

Plot it: see §C5.

## §C3.14 `apply_ufunc` for per-gridpoint ops

Some functions (like `scipy.stats.linregress`) only accept 1D arrays. Looping over every `(lat, lon)` works but takes hours. `xr.apply_ufunc` runs your 1D function at every grid point in parallel — same logic, ~100× faster.

```python
from scipy.stats import linregress

def linregress_1d(x, y):
    """1D linear regression returning slope, r, p — NaN-safe."""
    mask = np.isfinite(x) & np.isfinite(y)
    if mask.sum() < 3:                  # need ≥3 points
        return np.nan, np.nan, np.nan
    res = linregress(x[mask], y[mask])
    return res.slope, res.rvalue, res.pvalue

slope, r, p = xr.apply_ufunc(
    linregress_1d, da_x, da_y,
    input_core_dims=[['time'], ['time']],   # the 1D axis to reduce over
    output_core_dims=[[], [], []],          # 3 scalar outputs per gridpoint
    vectorize=True,                         # loop over non-core dims (lat, lon)
    dask="parallelized",                    # run in parallel via Dask
    output_dtypes=[float, float, float],
)
```

The output `slope`, `r`, `p` are 2D `(lat, lon)` DataArrays. `vectorize=True` is what lets xarray call your scalar-output 1D function at every grid point.

**Dask chunking caveat.** If your input is chunked along `time` (common with `open_mfdataset`), apply_ufunc will see partial time series at each grid point and return wrong answers. Put the whole time axis in one chunk before applying:

```python
da_x = da_x.chunk({'time': -1})
da_y = da_y.chunk({'time': -1})
```

**Lazy results.** `apply_ufunc` with `dask="parallelized"` returns lazy Dask arrays — they hold the *recipe*, not the values. Force the computation once so re-plotting doesn't recompute:

```python
slope = slope.compute()
r = r.compute()
p = p.compute()
```

See §C6.8 for the full temporal-correlation-map workflow.
