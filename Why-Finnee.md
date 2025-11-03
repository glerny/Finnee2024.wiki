# Why Finnee?

Finnee 2024 is a specialized MATLAB toolbox designed to advance the untargeted analysis of liquid chromatography-high resolution mass spectrometry (LC-HRMS) datasets, particularly those acquired as continuous MS1 profile scans. This toolbox addresses key challenges faced in metabolomics and related fields by offering robust data processing, feature detection, and visualization capabilities that leverage the full resolution and information content of profile spectra.

## Key Advantages of Finnee 2024

- **Optimized for Profile Scan Data:** Unlike many tools that convert profile scans to simpler centroid formats, losing valuable data, Finnee 2024 works on profile MS1 scans, preserving fine details and improving feature coverage.

- **Advanced Feature Extraction:** Finnee detects regions of interest (ROIs) in 3D space (m/z, retention time, intensity), extracting chromatographic peaks with accuracy and offering machine learning-based filtering to reduce false positives.

- **Parallel Computing Friendly:** The data structure and toolbox functions are designed for processing large-scale studies by enabling parallel computation on independent LC-HRMS datasets.

- **Transparency and Flexibility:** Each transformation and processing step is recorded, allowing for reproducibility, troubleshooting, and flexible re-analysis of individual features.

## Why Choose Finnee?

Traditional untargeted metabolomics software often simplifies profile scans into centroid data to reduce file size and computational load, but at the expense of losing valuable resolution and sensitivity. Finnee’s approach maintains the full information from profile scans, enabling:

- Better detection of features, including low-abundance metabolites.
- More detailed chromatographic and spectral profiling.
- Improved control over data quality and error analysis.

## Interpolation of all MS scans to a unique master m/z scans

### Reference

Erny, G. (2024). Finnee 2024 – a Matlab toolbox for untargeted analysis of LC-HRMS datasets with MS1 scans acquired as continuous scans. ChemRxiv. [doi:10.26434/chemrxiv-2024-1zk33](https://chemrxiv.org/engage/chemrxiv/article-details/662bd5fb21291e5d1dcc6568) This content is a preprint and has not been peer-reviewed.
