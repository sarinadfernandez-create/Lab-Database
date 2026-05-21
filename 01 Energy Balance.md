The starting point for climate science: where does Earth's energy come from, and where does it go? ID prefix: `S1`.

---

## §S1.1 The big picture

Earth gets energy from the **Sun** (shortwave radiation) and loses energy to space (**longwave** / infrared radiation). In a steady climate, **incoming = outgoing**. If that balance tips even slightly (e.g. from extra greenhouse gases), the planet warms or cools.
![[Screenshot 2026-05-19 at 1.34.52 PM.png|496]]

## §S1.2 Wavelength basics

Radiation comes in different wavelengths $\lambda$. Higher temperature → shorter wavelengths.

- **Shortwave (SW)** = solar = visible + UV (0.3–4 μm).
- **Longwave (LW)** = thermal infrared from Earth (4–100 μm).

Energy of a photon: $E = h\nu = hc/\lambda$ (Planck's relation).

## §S1.3 Stefan–Boltzmann law

Total energy radiated per unit area by a blackbody (a perfect emitter):

$$F = \sigma T^4$$

where $\sigma = 5.67 \times 10^{-8}$ W m⁻² K⁻⁴ and $T$ is in **Kelvin** (°C + 273.15).

> [!warning]
> Always convert to K before using this. Plugging in °C gives nonsense.

## §S1.4 Albedo
The fraction of incoming radiation that's **reflected** (vs. absorbed):

$$A = \frac{E_\text{reflected}}{E_\text{total}}$$

So $E_\text{absorbed} = (1 - A) E_\text{total}$.

| Surface | Albedo |
|---|---|
| Ocean | 0.02–0.10 |
| Forest | 0.06–0.18 |
| Grass / soil | 0.10–0.25 |
| Desert (sand) | 0.35–0.45 |
| Sea ice | 0.20–0.70 |
| Fresh snow | 0.75–0.95 |
| Thick cloud | 0.60–0.70 |

Earth's average (planetary) albedo: **≈ 0.30**.

Why it matters: albedo controls how much sunlight Earth actually absorbs. Ice melts → exposed dark ocean → more absorption → more warming → more ice melt = **ice-albedo feedback** (positive feedback).

## §S1.5 Climatology and anomaly
These are the two most-used concepts in the lab.

- **Climatology** = long-term average. Usually per-month: 12 maps representing the average Jan, Feb, ..., Dec.
- **Anomaly** = a value minus its climatology. Shows departures from "normal."

See §M4.3, §M4.4 for the math; §C3.7 for the xarray code. The lab's default baseline is 1991–2010.

## §S1.6 Radiative forcing

A measure of how much a factor (e.g. doubling CO₂, a volcanic eruption) **changes the energy budget** at the top of the atmosphere. Units: W/m².

- Positive forcing → warming.
- Negative forcing → cooling.

Cumulative anthropogenic forcing since 1750 is ≈ **+2.3 W/m²** (mostly CO₂; aerosols partially offset). The natural (solar) forcing over the same period is tiny in comparison (~0.05 W/m²).

## §S1.7 Greenhouse effect (mechanism)

1. Solar SW radiation passes through the atmosphere and is absorbed at the surface.
2. The warm surface emits LW (infrared) — Stefan–Boltzmann.
3. **Greenhouse gases** (H₂O, CO₂, CH₄, N₂O, O₃) absorb LW and re-emit it both up and down.
4. The downward re-emission warms the surface further.

The atmosphere is mostly transparent to SW but opaque to certain LW bands — this asymmetry is what traps heat. Without it, Earth would be ≈ -18°C instead of +15°C.

## §S1.8 Latitudinal energy imbalance

- Tropics: solar input >> LW emission → net energy **gain**.
- Poles: solar input << LW emission → net energy **loss**.

This drives **atmospheric and oceanic circulation** — winds and currents carry heat from equator to poles, equalizing the imbalance. Without transport, tropics would cook and poles would be much colder than they are. See §S2.5 for the atmospheric piece.

## §S1.9 Three roles of clouds

A complication: clouds do three things, and the net effect depends on the cloud type.

1. **Reflect solar** (cooling, ↑ albedo).
2. **Trap infrared** (warming, like greenhouse gases).
3. **Heat the atmosphere via latent heat** during condensation.

Low/thick clouds: net cooling. High/thin (cirrus): net warming. Modeling clouds well is the single biggest source of uncertainty in climate projections.
