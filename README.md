# Molecular dynamics of liquid n-alkanes

**BSc research · Jagiellonian University · GROMACS 2022.4**

This project compares molecular-dynamics predictions for **n-octane, n-dodecane and n-pentadecane** using OPLS/AA (1996, 2013 and 2022 parameterizations) and CHARMM36 force fields.

## Research question

How does force-field selection affect the simulated density, enthalpy of vaporization and translational diffusion of liquid n-alkanes?

Production simulations used a target temperature of 298.15 K, a 2 fs integration timestep and 100 ns trajectories. System sizes and specific configurations vary by force field; the original simulation inputs are retained under [`data/`](data/).

## Selected result

For n-pentadecane, the calculated density with OPLS/AA 2022 was **768.962 kg/m³**, compared with a reference of **765 kg/m³**. Results for the other force fields, n-octane and n-dodecane, together with additional properties, are documented in [`Podsumowanie.md`](Podsumowanie.md).

![Density analysis with OPLS/AA 2022](Wykresy/OPLS_NEW/Density/OPLS_NEW_densityplot.png)

## Repository contents

| Path | Contents |
| --- | --- |
| [`Podsumowanie.md`](Podsumowanie.md) | Numerical results, simulation parameters and reference comparisons |
| [`REFERENCES.md`](REFERENCES.md) | Published force-field literature and DOI links |
| [`Wykresy/`](Wykresy/) | Density and energy plots with Python plotting scripts |
| [`Density_Results/`](Density_Results/) | Density calculations |
| [`VaporizationEnthalpy_Results/`](VaporizationEnthalpy_Results/) | Vaporization enthalpy calculations |
| [`Dyfuzja_Translacyjna_Wyniki/`](Dyfuzja_Translacyjna_Wyniki/) | Translational diffusion calculations |
| [`data/`](data/) | Molecular-dynamics inputs and topologies |
| [`Dziennik_Licencjacki.md`](Dziennik_Licencjacki.md) | Laboratory notes and research log (Polish) |

## Reproduction

Reproducing the simulations requires GROMACS, the relevant force-field files and sufficient compute resources. The repository retains experimental input files and intermediate outputs, rather than a fully automated simulation workflow.

**Author:** Daniel Drabik
