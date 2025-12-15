# Finnee functionalities

Finnee2024 provides a range of capabilities for detailed, untargeted analysis of LC‑HRMS datasets acquired as continuous profile scans. It combines advanced data transformation methods, noise‑reduction strategies, and machine‑learning‑based feature filtering to generate reliable feature lists for downstream interpretation. Like most MATLAB toolboxes, Finnee2024 is organised as a collection of functions, each performing a specific task on MS<sup>1</sup> data.

In this section, the focus is on “global” functions that act on all MS scans from a complete experiment. In Finnee, MS scans from a single run are organised into datasets, each representing all spectra after a given transformation. A global function reads all MS scans from one dataset and writes the transformed scans to a new dataset, enabling a multi‑step processing pipeline that improves data quality and facilitates parallelism and quality control at each stage ([1](#References-1)).

---

## 1. Finnee constructor method

To start using Finnee in MATLAB, create the main Finnee object:

myFinnee = Finnee;

text

A dialog will prompt you to select an mzML file, and then to choose the name and location of the folder where all data will be stored.[web:10] This folder will have the `.fin` extension, and the Finnee object will be saved in it as `myFinnee.mat`.[web:10] The file `AcquisitionData.mat` contains metadata extracted from the mzML file, while `Dataset1` contains the original MS1 profile scans, saved as binary files in the `Scans` subfolder, with only minimal preprocessing (e.g. basic despiking if enabled).[web:10]

For more information and additional options, see [Finnee constructor method](Finnee-constructor-method).

---

## 2. Interpolation to new axes

A key step in Finnee2024 is the interpolation of all MS1 profile scans to a common master mz axis.[web:10] This provides a consistent mz grid across all scans and allows efficient retrieval of data matrices where rows correspond to scan index (or time) and columns to mz values, which simplifies later transformations and visualisation.[web:10] The same function can also interpolate to a new, regularly spaced time axis if desired.[web:10]

This interpolation should always be applied before running other global transformations.[web:10]

### Interpolate2D

The function `Interpolate2D` uses a bilinear‑style approach to interpolate intensities in both the time and mz dimensions.[web:2][web:10] The MATLAB call is:

myFinnee = myFinnee.Interpolate2D(dts, myAxis);

text

- `dts` (usually `1`) is the dataset index containing the input MS scans.  
- `myAxis` is a structure defining the new axes, with fields `myAxis.TimeAxis` and `myAxis.mzAxis` (names may differ slightly depending on your implementation; keep them consistent across the wiki and code).  

If `myAxis` is omitted:

myFinnee = myFinnee.Interpolate2D(dts);

text

- The master mz axis is estimated automatically, typically from the scan containing the highest information content.[web:10]  
- The original time axis is retained (no time resampling).[web:10]  

For more information and additional options, see [Interpolate2D](Interpolate2D).

---

## 3. Pseudo‑enhanced peak efficiency

### mkDerivatives

The function `mkDerivatives` generates derivative‑based datasets (pseudo‑enhanced LC‑HRMS¹ data) by applying cycles of Gaussian smoothing and differentiation.[web:10] The MATLAB call is:

myFinnee = myFinnee.mkDerivatives(dts, 'cycles', myVector);

text

- `dts` is the dataset index in which all scans have already been interpolated to a master mz axis and, ideally, to an equally spaced time axis (see section 2).[web:10]  
- The keyword `'cycles'` specifies that the following vector defines the sequence of smoothing cycles.  
- `myVector` is a vector whose length sets the number of cycles, and whose elements define the size (width) of the Gaussian smoothing filter used at each cycle.  

Because this approach is sensitive to noise, it is recommended to:

- Start with a single cycle, using a width close to the average number of scans per chromatographic peak.  
- If noise control is satisfactory, add additional cycles, reducing the filter width by roughly 30 % per cycle, while keeping filter widths odd for symmetry (e.g. `myVector = [21, 15, 11, 7, 5]`).  

For more information and additional options, see [mkDerivatives](mkDerivatives).

---

## 4. Baseline correction

### BaselineCorrection

This legacy function was used in earlier versions of Finnee for baseline drift correction, but it is now discontinued in Finnee2024.[web:10] Baseline correction in the current version is handled by newer routines based on asymmetrically reweighted penalised least squares (arPLS) and related methods; users are encouraged to rely on the updated baseline‑correction functions documented elsewhere in this wiki.[web:10]

---

## References

1. 1. Erny G. Finnee 2024 – a Matlab toolbox for untargeted analysis of LC-HRMS datasets with MS1 scans acquired as continuous scans. [ChemRxiv. 2024; doi:10.26434/chemrxiv-2024-1zk33](https://chemrxiv.org/engage/chemrxiv/article-details/662bd5fb21291e5d1dcc6568){:target="_blank"} This content is a preprint and has not been peer-reviewed.