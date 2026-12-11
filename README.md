# Coastal turbidity and river plumes of Africa

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25092075.svg)](https://doi.org/10.5281/zenodo.25092075)

**Open the viewer: https://africa-estuary-marine-flow-responses.github.io/coastal-turbidity-viewer/**

An interactive map of how often the coastal waters of Africa and Madagascar are turbid, and of when
and how often 587 rivers deliver turbid water to the sea, from 29 years of daily satellite ocean
colour (September 1997 to November 2026).

## What the viewer shows

**The map.** For every 4 km sea pixel within 60 km of African land, the share of observed days on
which the water was turbid. Three measures can be switched:

- *relative*: suspended matter at least twice the same day's background for that distance from the
  coast in the surrounding ~300 km, and at least 2 g m⁻³, so a pixel counts only when it stands
  out from its own coast that day;
- *at least 5 g m⁻³* and *at least 10 g m⁻³*: fixed thresholds.

Pixels observed on fewer than 100 days are left blank.

**The river mouths.** The ocean outlets of all African rivers of Strahler order 4 or higher (587),
shown as dots sized by modelled mean flow and coloured either by their share of river-plume days or
by their trend. Clicking a river opens its card:

- when the river reaches the sea: river-plume and turbid days by calendar month;
- year by year, 1998–2025, with the coast either side for comparison and a trend test;
- the seasonal cycle by decade;
- how turbid the mouth gets (days above 5, 10 and 20 g m⁻³);
- notes where the result needs care (small river, frequent cloud, mouth too narrow for 4 km).

A **river-plume day** is a day on which the water at the mouth is at least twice its coastal
background *and* at least twice as turbid as the coast 8–30 km either side. This separates water
from the river itself from turbidity along the whole coast (wind-driven resuspension, blooms).

Each river card can be linked directly, e.g. `…/#AFC0511`.

## How to read it

- 4 km pixels resolve large mouths and plumes. Small rivers show a plume only in large floods, and
  mouths inside narrow estuaries or bays may not be observed at all.
- Persistent cloud (for example the Gulf of Guinea) leaves few clear days; cards say so.
- On shallow, clear banks (e.g. Banc d'Arguin, Gulf of Gabès) part of the signal may be the seabed.
- A trend is reported only where it holds over 1998–2025 and 2003–2025, is not shared by the coast
  either side and does not simply follow the number of satellite observations (the satellite
  record changes over time). Even then it says that plumes reached the sea more or less often, not
  why.
- River flow on the cards is a modelled long-term mean (HydroRIVERS/WaterGAP, 1971–2000), not a
  gauged value.

## Data and credits

- **Ocean colour:** Copernicus-GlobColour, Global Ocean Colour Bio-Geo-Chemical L3 daily, 4 km,
  multi-sensor remote-sensing reflectance at 670 nm (OCEANCOLOUR_GLO_BGC_L3_MY_009_103),
  E.U. Copernicus Marine Service Information, https://doi.org/10.48670/moi-00280. Suspended matter
  from reflectance with the algorithm of [Nechad et al. (2010)](https://doi.org/10.1016/j.rse.2009.11.022).
- **Rivers and outlets:** HydroRIVERS v1.0 (Lehner and Grill 2013), https://www.hydrosheds.org.
- **River selection and identifiers (AFC…):** coastal catchments of Strahler order 4 and higher
  (coastal-strahler4), derived from HydroSHEDS by L. van Niekerk, CSIR (2026, unpublished).
- **River names:** African estuary candidate inventory v1.4 (L. van Niekerk, CSIR; see Van Niekerk and
  Taljaard 2025); Natural Earth;
  GeoNames (CC-BY 4.0, https://www.geonames.org). Each card says where its name comes from.
- **Land and borders:** Natural Earth 1:10m (public domain).
- **Map:** Leaflet.

Van Niekerk L and Taljaard S. 2025. Southern African Estuaries: Physical states associated with
estuarine ecosystem types and application in E-flow studies. CSIR Report No.
CSIR/SPLS/CSys/PGR/2025/0008/B. Stellenbosch, South Africa.

## How to cite

Smith, M.E. and van Niekerk, L. (2026). Coastal turbidity and river plumes of Africa
(viewer, version 1.0.1). Council for Scientific and Industrial Research. https://doi.org/10.5281/zenodo.25092075

This DOI always leads to the newest version. To cite one version exactly, use its own DOI
(version 1.0: https://doi.org/10.5281/zenodo.25092076).

## Versions

The version shown in the viewer's panel matches a release of this repository, each archived on
Zenodo with its own DOI (all versions: https://doi.org/10.5281/zenodo.25092075; version 1.0:
https://doi.org/10.5281/zenodo.25092076); `CHANGELOG.md` says
what changed. Earlier versions stay available under the repository's releases. A new minor version
(1.1, 1.2 …) means updated data with the same method; a new major version (2.0) means a change of
method.

## Licence

The data in this repository (map layers, river mouths, river cards and river lines) are licensed
under the [Creative Commons Attribution 4.0 International licence (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/):
you may share and adapt them for any purpose, provided you cite them as above. The viewer page
(`index.html`) is under the MIT licence (`LICENSE`). The source data remain under their own terms
(see Data and credits).

© 2026 Council for Scientific and Industrial Research (CSIR).

## Contact

Marie Smith (CSIR), MSmith2@csir.co.za, and Lara van Niekerk (CSIR), LvNieker@csir.co.za.

## Files

`index.html` is the viewer. It loads: `grid.json` and `rel.png`, `abs5.png`, `abs10.png` (map
layers), `land.geojson`, `borders.geojson`, `rivers_major.geojson`, `rivers_minor.geojson` (base
map), `mouths.json` (one entry per river mouth) and `rivers_0.json` … `rivers_5.json` (the river
cards). The processing itself is not part of this repository.
