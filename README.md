### Andrew Sommerlot

Hydrologist and scientific software developer. PhD in biological systems engineering (watershed hydrology and
water-quality modeling with SWAT), modeling team on the EPA Chesapeake Bay Program's Phase 6 watershed model, then
seven years building production ML and data systems. Moving to West Michigan.

**Current work**

- [**dc-cooling-water**](https://github.com/drmerlot/dc-cooling-water): weather-driven data center cooling water
  models (cooling towers, closed loop, lake-source) with vectorized Monte Carlo ensembles, xarray and dask, CSDMS
  Basic Model Interfaces, and results published as zarr in a STAC catalog. The model behind
  [Water Ledger](https://waterledger.org/mi/), a public tool for every Michigan city and township.
- [**attains-trace**](https://github.com/drmerlot/attains-trace): trace any US watershed downstream or upstream and
  list the impaired waters, causes and TMDLs along the way (EPA ATTAINS, USGS WBD); geopandas, and a PostGIS mirror
  that runs the traces as recursive SQL.
- [**rivershapeml-more-data**](https://github.com/northlinehydrology/rivershapeml-more-data): rebuilds a national
  channel-geometry model's training data from the USGS Water Data OGC API and re-predicts it for NHDPlus reaches.
- [**gradeline**](https://github.com/drmerlot/gradeline): building-level water-risk features from lidar terrain,
  soils and land cover (rasterio, geopandas, numba priority-flood, HAND).
- [**shoal-twin**](https://github.com/drmerlot/shoal-twin): EPA SWMM calibrated to a USGS gauge through pyswmm,
  with machine-learning surrogates.
- [**custom-pytorch-metal-ops-demo**](https://github.com/drmerlot/custom-pytorch-metal-ops-demo): PyTorch operators
  written as Metal GPU kernels behind a C++ extension.

**Earlier:** [getMet](https://github.com/drmerlot/getMet) (R, on CRAN), meteorological data for hydrologic models;
[vsa-gfs-forecast](https://github.com/drmerlot/vsa-gfs-forecast), the SWAT-VSA and NOAA GFS coupling (Environmental
Modelling & Software, 2016).

Python · xarray · geopandas · rasterio · dask · zarr · STAC · PostGIS · numpy · PyTorch · R · SQL
