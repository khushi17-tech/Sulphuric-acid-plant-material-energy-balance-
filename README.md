# Material and Energy Balance of a 100 TPD Sulphuric Acid Plant

I did this as a self-study project in December 2026. I wanted to work out what goes into and comes out of a plant making 100 t/day of 98% H2SO4 by burning sulphur, using the double contact double absorption (DCDA) process. It is a preliminary balance, not a detailed design.

## How the process works

Sulphur is burnt in dry air to give SO2, which is converted to SO3 over a V2O5 catalyst and then absorbed to make acid. Here is a simplified flow diagram:

```mermaid
flowchart LR
    A[Air] --> D[Drying tower] --> F[Sulphur burner]
    S[Molten sulphur] --> F
    F -->|SO2 gas| W[Waste heat boiler] --> C1[Converter beds 1 to 3, V2O5]
    C1 --> I[Intermediate absorber] --> C2[Converter bed 4] --> FA[Final absorber] --> ST[Stack]
    I --> T[Acid circulation tank]
    FA --> T
    P[Process water] --> T --> PR[98% H2SO4]
```

To keep it readable, I have left out the gas coolers and reheat exchangers between the converter beds.

## Reactions

| Step | Reaction | Heat released (kJ/mol) |
|---|---|---|
| Combustion | S + O2 -> SO2 | 296.8 |
| Conversion | SO2 + 1/2 O2 <-> SO3 | 98.9 |
| Absorption | SO3 + H2O -> H2SO4 | 132.5 |

## What I found

| Quantity | Value |
|---|---|
| Commercial sulphur (99.5% pure) | 32.3 t/day |
| Dry air | about 8,900 Nm3/h |
| Process water | 20.0 t/day |
| Total reaction heat | 529 GJ/day (6.1 MW) |
| Steam at 40 bar | about 118 t/day (1.2 t per t of 100% acid) |
| Burner outlet temperature | about 1,040 C |
| SO2 emission | 1.31 kg per t of 100% acid |

My estimated SO2 emission is within the CPCB limit of 2.0 kg/t for new units up to 300 t/day
([CPCB standard](https://cpcb.nic.in/Emission-Standards-Sulphuric-Acid-Plant/)).
The sensitivity sheet showed me how much conversion matters: at 99.5% or lower, the plant would exceed this limit.

## What I assumed

- Complete sulphur combustion; 99.8% overall converter conversion; 99.9% SO3 absorption
- 10.5 mol% SO2 at burner outlet; dry air taken as 21% O2 and 79% N2
- 70% of burner and converter heat recovered as steam

## What this model does not cover

- I only did an overall balance, so the individual converter beds and the two absorption stages are not solved separately.
- I assumed the conversions instead of calculating them from equilibrium or kinetics.
- The energy balance uses reaction enthalpies at 25 C. I have not solved sensible heat, heat of dilution or losses in detail.

## What is in the file

`Sulphuric_Acid_Plant_Balance.xlsx` has the inputs, material balance, energy balance and sensitivity analysis. The sheets are linked by formulas, so you can change an input and see the results update.
