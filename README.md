# KFE-050: First-Wall Thermomechanics and Fatigue Life of Plasma-Facing Components Under Combined Surface and Volumetric Loading in a Compact Spherical-Tokamak Breeder

- **Paper:** [10.5281/zenodo.24546859](https://doi.org/10.5281/zenodo.24546859)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The thermomechanics-and-fatigue account for the first wall and plasma-facing components of Hyperion, a compact negative-triangularity spherical-tokamak breeder, under combined surface and volumetric loading at a wall load of 1.885 MW/m2 and a neutron power of 67.79 MW. The coupled conjugate-heat-transfer, thermoelastic, radiation-damage and fatigue problem is posed at the frozen design point and each candidate failure mode is solved from its governing equations. The self-cooled lithium first wall runs at a peak RAFM structural temperature of 516 C, a 34 C margin to the 550 C limit (94% of the limit), contingent on a channel depth \<= 6 mm; a helium-cooled HCPB configuration overruns to 712 C and is rejected. The cumulative Palmgren-Miner fatigue damage from pulsed thermal cycling is 3e-6 and the demountable-joint fatigue life is 1.09e6 cycles, 5434x the 200-mate duty. Helium-bubble swelling is 0.024% (tungsten) and 0.017% (Fe-9Cr) per full-power year against a 1 to 5% tolerance, and tungsten sputter recession is 0.1 to 0.3 mm/yr at the sub-500 eV edge. Every mechanical and materials mode carries margin; the single binding constraint is bulk neutron displacement damage at 18.85 dpa/fpy, which sets a scheduled-replacement cadence sized by a first-principles calculation. Design point P_fus 85.04 MW, Q 3.076, I_p 9.66 MA, B_0 8.0 T, centrepost 16.84 T, R_0 1.20 m, delta -0.30. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`first-wall-thermomechanics-and-fatigue-life-of-plasma-facing.pdf`](first-wall-thermomechanics-and-fatigue-life-of-plasma-facing.pdf) | The paper, print-clean PDF |
| [`first-wall-thermomechanics-and-fatigue-life-of-plasma-facing.html`](first-wall-thermomechanics-and-fatigue-life-of-plasma-facing.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-050%20%E2%80%94%20first-wall-thermomechanics-and-fatigue-life-of-plasma-f/first-wall-thermomechanics-and-fatigue-life-of-plasma-facing.html)) |
| [`KFE-050_package/`](KFE-050_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-050_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-050_LICENSE-DATA`](KFE-050_package/KFE-050_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-050_package
sh KFE-050_verify.sh       # check every file against its SHA-256 checksum
sh KFE-050_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-050_REPRODUCE.md`](KFE-050_package/KFE-050_REPRODUCE.md).
Provenance and validation: [`KFE-050_PROVENANCE.md`](KFE-050_package/KFE-050_PROVENANCE.md).
Field definitions: [`KFE-050_DATA_DICTIONARY.md`](KFE-050_package/KFE-050_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *First-Wall Thermomechanics and Fatigue Life of Plasma-Facing Components Under Combined Surface and Volumetric Loading in a Compact Spherical-Tokamak Breeder*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546859

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
