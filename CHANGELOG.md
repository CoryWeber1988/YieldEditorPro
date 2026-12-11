# Changelog

All notable changes to this project are documented here. Dates are in `YYYY-MM-DD`.

## [[2026-12-10]
- added colour map by more attributes
- improved polygon calibration factor adjustments
- fixed errors for moisture calculations

## [2026-11-30]

### Added
- direction based flow delay calculation with optional user controls for fine tuning.

## [2026-11-01]

### Added
- point exports also have option to use interpolation to replace "error" points with cleaned yield.  Goal is to create continuous maps that do not have disjointed gaps due to the cleaning process and are still realistic for field patterns.
  
## [2026-10-15]

### Added
- polygon selection tool under balancing tab
- reordering ability of the balancing tools
- adjust polygon area using a percentage factor to scale yield or moisture readings up or down in target areas

### Changed
- flow delay calculation occurs after balancing by default now to improve calculations

### [2026-10-05]

### Added
- automatic flow delay calculation method used in original yield editor tool using the paper "DETERMINING YIELD MONITORING SYSTEM DELAY TIME WITH GEOSTATISTICAL AND DATA SEGMENTATION APPROACHES" by S. O. Chung, K. A. Sudduth, S. T. Drummond. Found at https://www.ars.usda.gov/ARSUserFiles/50701000/cswq-0036-128359.pdf
  
## [2026-10-02]

### Changed
- Fixed polygon select tool.  System was drawing polygon but not actually being used to delete features.

## [2026-09-16]

### Added
- Open-source release: README, AGPLv3 license, contributing guide, and this changelog.
- Drag-to-reorder filter list, with a checkbox to switch between the traditional fixed USDA filter order and a user-defined order.
- Streamlined export column-set option — export just the cleaned wet/dry/moisture values under their *original* column names, alongside the existing "Full" (original + cleaned columns) export.
- Ordinary Kriging as an alternative to IDW for GeoTIFF raster interpolation, with an optional manual variogram range.
- Esri Aerial Imagery Hybrid basemap (imagery + labels overlay), plus OpenTopoMap and Humanitarian OSM basemap options.
- In-app Help tab sections: tool overview, USDA Yield Editor attribution, and developer/contact info.

### Changed
- Removed CARTO basemap options (they require an API key, which doesn't fit a single keyless HTML file).
- Moved the map zoom (+/−) control from the top-left to the bottom-left, so it no longer overlaps the "Colour map by" panel.

### Earlier
- Separate, independently-optional Dry/Processed Yield and Wet/Unprocessed Yield column mapping, with a user-chosen primary yield column driving filters and pass-outlier detection.
- Core pipeline: Import (AgLeader Text / CSV / GeoJSON / Shapefile), column-mapping auto-detection, date/machine/moisture Balance, the full USDA Yield Editor Filter set, Post-Cal scale-total calibration, boundary import, and CSV/GeoJSON/Shapefile/AgLeader Text/GeoTIFF export.
- Session save/load, and a downloadable Markdown/HTML summary report.
