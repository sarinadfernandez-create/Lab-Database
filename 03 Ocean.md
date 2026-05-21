The slow, salty cousin of the atmosphere. Holds ~1000× more heat per unit volume, has its own circulation, and is the long-term controller of climate. ID prefix: `S3`.

---

## §S3.1 Seawater basics

- **Average salinity:** 34.7 psu (~35 g of salt per kg seawater). Most of the ocean is between 34.6 and 34.8 psu — remarkably uniform.
- **Average temperature:** ~3.5°C (most of the ocean is the cold deep ocean).
- **Composition** of dissolved salts is very constant globally; only the total concentration varies.

Why salty? Rivers bring in dissolved salts from rock weathering; evaporation removes water but leaves salts behind. Salt loss is very slow.

## §S3.2 SST patterns

**Sea surface temperature** (SST, code: `tos`). Patterns to know:

- Warmest in the tropics (~28°C), cools toward the poles.
- Western edges of ocean basins (Gulf Stream, Kuroshio) are warmer at a given latitude than eastern edges — boundary currents bring tropical water poleward.
- Cold "tongues" of upwelling along the equator and at eastern subtropical margins (Peru, California, Benguela).

## §S3.3 SSS patterns

**Sea surface salinity** (SSS, code: `sos` or `so` at surface level):

- **Subtropics** (~30°): saltier (high evaporation, low rainfall — under Hadley cell descending branches).
- **Equatorial band**: fresher (heavy ITCZ rainfall).
- **High latitudes**: fresher (cold air can't hold much moisture, less evaporation; runoff from rivers; sea ice formation/melt).
- **Atlantic** is generally saltier than the **Pacific** at the same latitude—important for circulation.

## §S3.4 Density

Seawater density depends on **temperature, salinity, and pressure**. The formula is empirical — not a nice closed form. Higher salinity, lower temperature, higher pressure → denser water.

Density drives the deep circulation: where dense water forms (cold + salty), it sinks.

## §S3.5 Thermohaline circulation ("the conveyor belt")

The global overturning circulation driven by density differences.

Big picture:
1. Cold, salty water forms in the **North Atlantic** (around Greenland/Labrador Sea) — it sinks.
2. Also sinks around **Antarctica** (Weddell, Ross Seas) — Antarctic Bottom Water.
3. Flows southward at depth, mixes around, and slowly returns to the surface in the Pacific & Indian.
4. Surface return flow brings warm water back to the Atlantic.

Timescale: ~1000 years for a full loop. Huge importance for long-term climate.

## §S3.6 Wind-driven circulation

Above the thermohaline layer, surface ocean currents are driven by **wind stress**.

- Trade winds drive westward equatorial currents.
- Westerlies drive eastward currents at mid-latitudes.
- The combination forms **gyres** — basin-scale rotating currents (e.g., the subtropical North Atlantic gyre, North Pacific gyre).

Gyres rotate clockwise in N hemisphere, counterclockwise in S — due to Coriolis (§S2.8).

**Subtropical gyres** are nutrient-poor (downwelling brings warm, depleted water). **Equatorial upwelling** and **high latitudes** are nutrient-rich (cold deep water with nutrients rises to surface).

## §S3.7 Mixed Layer Depth (MLD)

The depth of the well-mixed top of the ocean (code: `mlotst`, units: m).

- **Winter**: deep (cold surface, convection mixes water down). Can reach hundreds of m in N Atlantic, >1000 m in deep convection regions.
- **Summer**: shallow (sun warms a thin surface layer that floats on the colder water below). Often 10–30 m.

MLD controls how much of the ocean "talks to" the atmosphere on seasonal timescales, and how much light/nutrients are available to phytoplankton.

## §S3.8 Ocean nutrients and biology

The lab's biogeochem work (HW3) tracks several variables — see [[Conventions]] for codes/units.

- **NO₃ (nitrate)**: limiting nutrient in most of the ocean. Low in subtropical gyres (depleted), high at high latitudes and in upwelling zones.
- **Si (silicate)**: limits diatoms (silica-shelled phytoplankton). Highest in Southern Ocean.
- **Fe (iron)**: limits productivity in the Southern Ocean, equatorial Pacific, NE Pacific — places far from dust sources.
- **Phytoplankton biomass** (`phyc`): low in subtropics (no nutrients), high in upwelling regions and seasonally at high latitudes (spring blooms).
- **Primary production** (`intpp`): rate at which phytoplankton fix carbon.
- **Export production** (`epc100`): rate at which carbon sinks below 100m — the biological pump.
- **pCO₂** (`spco2`): partial pressure of CO₂ in surface seawater. Tells you whether the ocean is a CO₂ source or sink at that location (compare to atmospheric pCO₂).
- **Air-sea CO₂ flux** (`fgco2`): downward positive in the convention used. Cold high-latitude waters absorb CO₂; warm tropical upwelling outgasses it.

## §S3.9 Seasonal cycle at Station PAPA (50°N, 145°W)

Pattern to remember:

- **Winter**: deep MLD, high nutrients (mixing brings up nitrate), cold SST, low light → low phytoplankton.
- **Spring**: MLD shallows, light increases, nutrients still high → **spring bloom** (phytoplankton peak).
- **Summer**: shallow MLD, warm SST, but nutrients depleted in surface layer → bloom dies back.
- **Fall**: cooling deepens MLD again, sometimes small secondary bloom from re-introduced nutrients.

The biological pump (CO₂ uptake via phytoplankton) tracks this seasonal cycle. See [[Time series biogeochem example]] for the code that produces these plots.

## §S3.10 ENSO (briefly)

**El Niño – Southern Oscillation.** A coupled ocean–atmosphere mode in the tropical Pacific.

- Normal / La Niña: strong trade winds push warm water westward, cold upwelling along the equator and off Peru.
- El Niño: trade winds weaken, warm water sloshes east, equatorial upwelling weakens, the eastern tropical Pacific warms by 1–3°C.
- Global impact: changes rainfall patterns worldwide, affects global mean temperature.

1998 and 2016 and 2023–24 were strong El Niño years (and global temperature records).
