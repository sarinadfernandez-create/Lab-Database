# 05 Matplotlib + Cartopy

Plotting. [[matplotlib]] does the chart, [[cartopy]] adds map projections, coastlines, lat/lon ticks. ID prefix: `C5`.

```python
import matplotlib.pyplot as plt
import matplotlib as mpl
import cartopy
import cartopy.crs as ccrs
import cartopy.feature as cfeature
```

---

## §C5.1 The basic plot

```python
plt.plot(x, y)
plt.xlabel('time')
plt.ylabel('T (°C)')
plt.title('Philadelphia annual mean T')
plt.show()
```

Marker + color + label:
```python
plt.plot(x, y, marker='o', markersize=7, color='b', label='CESM2')
plt.legend()
```

## §C5.2 Subplots

Two flavors:

```python
# plt.subplot (the way Irina's notebooks use it)
fig = plt.figure(figsize=(18, 11))
ax = plt.subplot(nrow, ncol, i)   # 1-indexed!

# plt.subplots (returns fig + axes array)
fig, axs = plt.subplots(3, 4, figsize=(18, 11))
axs[0, 0].plot(x, y)
```

Tighten spacing:
```python
plt.subplots_adjust(left=0.03, bottom=0.03, right=0.89, top=0.91,
                    hspace=0.365, wspace=0.2)
plt.suptitle('Big title across all subplots', fontsize=19)
```

## §C5.3 Global map with cartopy

This is the recipe used in HW2 / HW3:

```python
fig, ax = plt.subplots(
    figsize=(14, 7),
    subplot_kw={'projection': ccrs.PlateCarree(central_longitude=180)}
)

ax.coastlines()
ax.add_feature(cartopy.feature.BORDERS, edgecolor='black')
ax.set_title('SST 1991–2010 average [°C]', size=22, pad=10)

# Contour levels — must span data range
levels = np.linspace(np.floor(np.nanmin(sst_map)),
                     np.ceil(np.nanmax(sst_map)), 81)

# THE plot: contourf is filled contours
contf = ax.contourf(lon - 180, lat, sst_map, levels)
# ^ NOTE the `lon - 180` — needed when central_longitude=180. See §C5.4.

# Colorbar
cbar = plt.colorbar(contf, drawedges=True, aspect=12, shrink=0.7)
cbar.set_ticks(np.arange(-2, 33, 2))
cbar.set_label('T (°C)', size=18, labelpad=40, rotation=0)

# Lat/lon ticks
ax.set_yticks(np.arange(-60, 61, 30), crs=ccrs.PlateCarree())
ax.set_ylabel('Latitude', fontsize=18)
ax.set_xticks(np.arange(0, 360, 60), crs=ccrs.PlateCarree())
ax.set_xlabel('Longitude', fontsize=18, labelpad=15)

plt.show()
```

## §C5.4 The longitude shift (`lon - 180`)

CMIP6 data is on a `0–360` longitude grid. When you set `central_longitude=180` (so the Pacific is centered), cartopy needs the data coordinates to be **relative to that center**. `lon - 180` shifts the grid into the `-180` to `+180` frame that matches.

If you set `central_longitude=0` instead, don't subtract.

## §C5.5 Anomaly map (diverging colormap)

For anomalies / differences, use a colormap that's symmetric around 0:

```python
cmap = mpl.cm.seismic     # red = positive, blue = negative, white at zero
# alternatives: 'RdBu_r', 'coolwarm', 'bwr'

# Make levels symmetric around 0
vmax = max(abs(np.nanmin(anom)), abs(np.nanmax(anom)))
levels = np.linspace(-vmax, vmax, 81)

contf = ax.contourf(lon - 180, lat, anom, levels, cmap=cmap)
```

Default `viridis` / `jet` colormaps are wrong for anomalies — they don't have a clear zero.

## §C5.6 Quick & dirty plotting

xarray has its own `.plot()` method. Use it for fast sanity checks:

```python
ds_mean.plot()                  # auto picks a sensible default
ds['tos'].isel(time=0).plot()  # one timestep as a map
```

Not pretty enough for a report but great for "did my data load right?"

## §C5.7 Saving figures

```python
plt.savefig('figure.png', dpi=300, bbox_inches='tight')
```

`bbox_inches='tight'` crops out empty whitespace.

## §C5.8 Common gotchas

- Subplot indices in `plt.subplot(nrow, ncol, i)` start at 1, not 0. (Different from numpy and python lists.)
- `plt.show()` blocks in scripts; in notebooks it's not needed (auto-displays).
- If your map is offset / blank, it's the projection/longitude mismatch. See §C5.4.
- `levels` for `contourf` must be monotonic. If `nanmin > nanmax` somehow (all NaN), `linspace` returns garbage.

---

## §C5.9 Snippet: full anomaly map

Combines everything. This is essentially HW3 Task 1 in compressed form.

```python
import numpy as np
import xarray as xr
import matplotlib.pyplot as plt
import matplotlib as mpl
import cartopy.crs as ccrs
import cartopy.feature as cfeature

# Load + reduce
path = '/glade/.../tos_Omon_CESM2_historical_r1i1p1f1_gr_185001-201412.nc'
ds = xr.open_mfdataset(path)

present = ds.sel(time=slice('1991', '2010'))['tos'].mean(dim='time', skipna=True)
past    = ds.sel(time=slice('1851', '1870'))['tos'].mean(dim='time', skipna=True)
anom    = present - past

# Plot
lon = anom.lon
lat = anom.lat
vmax = max(abs(np.nanmin(anom)), abs(np.nanmax(anom)))
levels = np.linspace(-vmax, vmax, 81)

fig, ax = plt.subplots(figsize=(14, 7),
    subplot_kw={'projection': ccrs.PlateCarree(central_longitude=180)})

ax.coastlines()
ax.add_feature(cfeature.BORDERS, edgecolor='black')
ax.set_title('SST anomaly: 1991–2010 minus 1851–1870 [°C]', size=20)

contf = ax.contourf(lon - 180, lat, anom, levels, cmap=mpl.cm.seismic)
cbar = plt.colorbar(contf, shrink=0.7, aspect=12)
cbar.set_label('ΔT (°C)', size=16)

ax.set_yticks(np.arange(-60, 61, 30), crs=ccrs.PlateCarree())
ax.set_xticks(np.arange(0, 360, 60), crs=ccrs.PlateCarree())
plt.show()
```
