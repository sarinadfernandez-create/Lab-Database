Structure, pressure, circulation patterns. ID prefix: `S2`.

---

## §S2.1 Composition

By volume of dry air:

- N₂: ~78%
- O₂: ~21%
- Ar: ~0.9%
- CO₂: ~0.043% (~427 ppm in 2025; was ~280 pre-industrial)
- Water vapor: extremely variable (0.00001% at South Pole, up to 4% in tropics)

The trace gases — CO₂, CH₄, N₂O, O₃, halocarbons — are the climate-relevant ones. They're a tiny fraction by volume but absorb infrared, which is why the [[04 Greenhouse Gases|greenhouse effect]] exists.

## §S2.2 Layers (bottom to top)
![[Screenshot 2026-05-19 at 1.49.20 PM.png|305]]

| Layer           | Top      | What's there                                                                                |
| --------------- | -------- | ------------------------------------------------------------------------------------------- |
| **Troposphere** | ~12 km   | Where weather happens. Holds 85% of atm mass and ~all water vapor. T decreases with height. |
| Stratosphere    | ~50 km   | Ozone layer (absorbs UV). T *increases* with height.                                        |
| Mesosphere      | ~85 km   | Coldest part of atmosphere (~-100°C at top).                                                |
| Thermosphere    | ~600 km  | Auroras here. T very high but density tiny.                                                 |
| Exosphere       | > 600 km | Fading into space.                                                                          |
![[Screenshot 2026-05-19 at 1.49.52 PM.png]]
Most climate dynamics live in the troposphere.

## §S2.3 Pressure

**Pressure** = force per unit area from the weight of air above.

- Standard sea-level pressure: 1013 hPa = 1 atm = 1013 mbar = 1.013×10⁵ Pa.
- Drops **exponentially** with height: $p(z) \approx p_0 e^{-z/H}$, where $H \approx$ 8 km (scale height).
- Why exponential? Hydrostatic balance: $dp/dz = -\rho g$. Density $\rho$ itself depends on $p$ (via ideal gas law), so the equation closes into exponential decay.

In climate datasets, vertical coordinates are often **pressure levels** (e.g. 850, 500, 200 hPa) rather than altitude. They're closely related but pressure is easier to work with thermodynamically.
![[Screenshot 2026-05-19 at 1.53.30 PM.png]]
## §S2.4 Convection vs subsidence

A foundational pattern in atmospheric circulation:
- **Heating** → air warms, rises (less dense). This is **convection**. Surface low-pressure forms. Rising air cools, water vapor condenses → clouds & rain.
- **Cooling** → air sinks (more dense). This is **subsidence**. Surface high-pressure forms. Sinking air is dry → clear skies, deserts.

This is why deserts cluster near 30° latitude (under the descending branch of the Hadley cell) and rainforests near the equator (under the ascending branch).

$$\text{Heating imbalance} \to \text{Temperature imbalance} \to \text{Pressure imbalance} \to \text{Wind}$$

## §S2.5 The three-cell circulation

Each hemisphere has three major circulation cells:

1. **Hadley cell** (0° to ~30°). *Thermally driven.* Air rises at the equator (rainy), flows poleward aloft, descends at ~30° (deserts), returns equatorward at surface as the **trade winds** (NE in N hemisphere, SE in S).
2. **Ferrel cell** (~30° to ~60°). *Dynamically driven* (response to the other two cells, not thermal). Surface winds: **westerlies**.
3. **Polar cell** (~60° to 90°). *Thermally driven.* Cold air sinks at pole, flows equatorward, rises at ~60°. Surface winds: **polar easterlies**.

![[Screenshot 2026-05-19 at 1.55.28 PM.png]]
## §S2.6 ITCZ (Intertropical Convergence Zone)

The band of intense rainfall near the equator where the two Hadley cells' surface winds **converge** and air rises. Defined as the latitude of maximum precipitation at each longitude.

- Average position: ~5°N.
- Shifts **seasonally** with the sun: more northward in July (~10–15°N over Asia/Africa), more southward in January (~5°S over the Pacific in some regions).
- Drives the monsoons.

## §S2.7 Trade winds, westerlies, easterlies

Surface wind names, by latitude band:

| Latitude | Wind | Direction |
|---|---|---|
| 60°–90° | Polar easterlies | From east |
| 30°–60° | Westerlies | From west |
| 0°–30° | Trade winds (easterlies) | From east |

"Westerly" = wind **from** the west. Confusing but standard.

## §S2.8 Coriolis (sketch)
![[Screenshot 2026-05-19 at 2.02.53 PM.png]]
Earth's rotation deflects moving air/water:

- Northern hemisphere: deflection to the **right**.
- Southern hemisphere: deflection to the **left**.
- Zero at the equator, maximum at the poles.

This is why air doesn't just flow straight from high to low pressure but spirals around. Cyclones spin counterclockwise (N hem) / clockwise (S hem).

Mathematically a cross product: $\vec F_\text{cor} = -2 \vec\Omega \times \vec v$. See §M1.7.

## §S2.9 Specific humidity & Clausius–Clapeyron

**Specific humidity** $q$ = mass of water vapor per mass of moist air (g/kg).

**Clausius–Clapeyron**: saturation vapor pressure rises *exponentially* with temperature.

$$\frac{de_s}{dT} = \frac{L_v\, e_s}{R_v T^2}$$

In rough numbers: the atmosphere can hold **~7% more water for every 1°C of warming.** This is one of the most important relations in climate, because:

- More water vapor → more latent heat → more energetic storms.
- More water vapor → positive feedback on warming (water vapor itself is a greenhouse gas).
- More water vapor → heavier extreme rainfall in a warmer climate.

## §S2.10 Vertical T & humidity structure

- T in the troposphere decreases roughly linearly with height (lapse rate ~6.5°C/km).
- T in the stratosphere increases with height (ozone absorbs UV → heats).
- Specific humidity peaks at the surface in the tropics, drops rapidly with height & latitude. Essentially zero in the polar/upper atmosphere.
