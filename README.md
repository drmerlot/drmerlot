### Andrew Sommerlot

[![Northline Hydrology](https://img.shields.io/badge/northlinehydrology-organization-3572a5?logo=github)](https://github.com/northlinehydrology)
[![northlinehydrology.com](https://img.shields.io/badge/northlinehydrology.com-website-3572a5)](https://northlinehydrology.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2)](https://www.linkedin.com/in/andrewsommerlot)
<br>
[![basinledger](https://img.shields.io/pypi/v/basinledger?label=basinledger&color=3572a5)](https://github.com/northlinehydrology/basinledger)
[![swatplus-bmi](https://img.shields.io/pypi/v/swatplus-bmi?label=swatplus-bmi&color=3572a5)](https://github.com/northlinehydrology/swatplus-bmi)
[![hecras-bmi](https://img.shields.io/pypi/v/hecras-bmi?label=hecras-bmi&color=3572a5)](https://github.com/northlinehydrology/hecras-bmi)
[![hechms-bmi](https://img.shields.io/pypi/v/hechms-bmi?label=hechms-bmi&color=3572a5)](https://github.com/northlinehydrology/hechms-bmi)
[![epaswmm-bmi](https://img.shields.io/pypi/v/epaswmm-bmi?label=epaswmm-bmi&color=3572a5)](https://github.com/northlinehydrology/epaswmm-bmi)
[![aermod-bmi](https://img.shields.io/pypi/v/aermod-bmi?label=aermod-bmi&color=3572a5)](https://github.com/northlinehydrology/aermod-bmi)
[![pypsa-bmi](https://img.shields.io/pypi/v/pypsa-bmi?label=pypsa-bmi&color=3572a5)](https://github.com/northlinehydrology/pypsa-bmi)
[![waterledger](https://img.shields.io/pypi/v/waterledger?label=waterledger&color=3572a5)](https://github.com/northlinehydrology/waterledger)

Hydrologist with eight years building data and ML systems in venture-backed tech. I build and couple watershed,
groundwater and stormwater models, mostly to answer one question: what does a large new water user (a data center, a
battery plant, a big irrigation well field) do to a basin's water over time?

PhD in biological systems engineering at Virginia Tech (watershed and water quality modeling with SWAT) and two years
on the modeling team for the Chesapeake Bay Program's Phase 6 watershed model. Basin studies under way through
[Northline Hydrology](https://northlinehydrology.com) in Virginia, Michigan and Texas.

**Coupling models** (open source under [northlinehydrology](https://github.com/northlinehydrology))

- [**basinledger**](https://github.com/northlinehydrology/basinledger): balances a basin's water each time step across
  coupled models (SWAT+ or NextGen on the surface, MODFLOW 6 below, SWMM for individual sites, and models of each
  water user), with every link conserving water.

**Standard models through BMI** ([Basic Model Interface 2.0](https://bmi.readthedocs.io), CSDMS). Each one steps the stock
model one window at a time under outside control, so it can run beside other models. All are on PyPI.

| Package | Model | |
|---|---|---|
| [swatplus-bmi](https://github.com/northlinehydrology/swatplus-bmi) | SWAT+ | daily steps; read state, set fluxes, save and branch; output identical to stock SWAT+ |
| [hecras-bmi](https://github.com/northlinehydrology/hecras-bmi) | HEC-RAS | unsteady 1D, 2D or both, through RAS's own restart files; tested on a FEMA BLE 2D model (Brushy Creek, TX) |
| [hechms-bmi](https://github.com/northlinehydrology/hechms-bmi) | HEC-HMS | through HMS's own saved states; passes CSDMS's bmi-tester ([DOI](https://doi.org/10.5281/zenodo.25065253)) |
| [epaswmm-bmi](https://github.com/northlinehydrology/epaswmm-bmi) | EPA SWMM 5 | SI units, with volumes and loads a daily ledger can book |
| [aermod-bmi](https://github.com/northlinehydrology/aermod-bmi) | EPA AERMOD | hourly steps; emissions in, concentrations and deposition out |
| [pypsa-bmi](https://github.com/northlinehydrology/pypsa-bmi) | PyPSA | rolling-window power dispatch, so a basin study can see the grid's response |

None of these is affiliated with the agencies or projects that make the models.

**Water use**

- [**waterledger**](https://github.com/northlinehydrology/waterledger): open models and public U.S. data for
  estimating the water use of data centers and other large new water users, in any state. Three packages on PyPI;
  powers [waterledger.org](https://waterledger.org/).
- [dc-cooling-water](https://github.com/drmerlot/dc-cooling-water): weather-driven data center cooling water, as
  Monte Carlo ensembles with a BMI.
- [attains-trace](https://github.com/drmerlot/attains-trace): trace any HUC12 watershed up or downstream and list
  the impaired waters, causes and TMDLs on the way (EPA ATTAINS, USGS WBD).
- [rivershapeml-more-data](https://github.com/northlinehydrology/rivershapeml-more-data): more USGS channel
  measurements for a national channel-geometry model.

**Earlier:** [getMet](https://github.com/drmerlot/getMet) (R, on CRAN),
[vsa-gfs-forecast](https://github.com/drmerlot/vsa-gfs-forecast) (SWAT-VSA with NOAA GFS forecasts, *Environmental
Modelling & Software*, 2016), [custom-pytorch-metal-ops-demo](https://github.com/drmerlot/custom-pytorch-metal-ops-demo)
(PyTorch operators as Metal GPU kernels).

SWAT/SWAT+ · MODFLOW 6 / FloPy · SWMM · HEC-HMS · HEC-RAS · Python · Fortran · R · SQL / PostGIS · xarray · dask ·
geopandas · rasterio · PyTorch
