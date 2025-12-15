# Finnee Functionalities

Finnee 2024 offers a range of functionalities to enable detailed, accurate, untargeted analysis of LC-HRMS<sup>1</sup> datasets acquired as continuous profile scans. It combines advanced data transformation methods, noise-reduction algorithms, and machine-learning-based feature filtering to produce reliable feature lists and meaningful biological insights. Like most MATLAB toolboxes, Finnee 2024 uses functions that will perform specific tasks. In this part, we will describe the "Global" functions that will transform all MS spectra from a complete experiment. In Finnee, MS spectra from a single run are organized into datasets, each containing all spectra after a given transformation. A global function will transform all MS scans from one dataset and save them in a new dataset. One of the strengths of Finnee lies in this multi-step data transformation pipeline, which improves the quality of raw spectral data and prepares it for feature extraction and statistical analysis. It facilitates parallelism and enables control over data integrity after each transformation.

---

## 1. The Finnee constructor method

To start using Finnee in MATLAB, create the main Finnee object by running:

> `myFinnee = Finnee;` 

After running, a prompt will ask you to select an mzML file, as well as the name and location of the folder where all data will be aggregated. The folder will be with the extension .fin, and the Finnee object will be saved in it with the name myFinnee.mat. The file AcquisitionData.mat contains metadata for the mzML file used. The folder Dataset1 contains all the original MS scans, saved as binary files with no or minimal transformation (despiking) in the scans folder. 

For more information and additional options, see [Finnee constructor method](Finnee-constructor-method)

---

## 2. Interpolation to new axes
The key approach of Finnee is to interpolate all MS scans (recorded as profiles) to a common mz axis, denominated the master axis. While scans are still recorded as usual, this enables the easy retrieval of data matrices with the scan number (or time) in the row and m/z values in the column, facilitating data transformation. This function also allows for interpolation of MS scans to a new time axis, allowing the use of a regularly spaced axis. All transformations and most data visualisations in Finnee used interpolated data. This step should always be the first one to be done. 

### Interpolate2d 
The function Interpolate2d uses a [bilinear approach](https://en.wikipedia.org/wiki/Bilinear_interpolation). The function to use in MATLAB is:

> `myFinnee = myFinnee.Interpolate2D(dts, myAxis);`

dts (usually 1) is the dataset number where the MS scans are stored. myAxis is used to define the new time and mz axis. If myAxis is not used (e.g. myFinnee = myFinnee.Interpolate2D(dts)), the mzAxis will be interpolated for the axis of the most intense scan, and the time axis is not changed. myAxis is a structure with two fields, myAxis.TimaAxis and myAxis.mzAxis.

For more information and additional options, see [Interpolate2D](Interpolate2D)

## 3. Pseudo-enhanced peak efficiency

### mkDerivatives
The function mkDerivatives is used to generate $d_2^n(\mathrm{LC-HRMS}^1)$ datasets. The function to use in MATLAB is

> `myFinnee = myFinnee.mkDerivatives(dts, 'cycles', myVector)`

dts (usually 1) is the dataset number where the MS scans are stored. In this dataset, all scans should have been aligned to a master m/z axis, and the time-axis intervals should be equally spaced (see 2. Interpolation to new axes). The 'cycles' code word indicates that the vector that follows will define cycle conditions. The size of the vector indicates the number of cycles, and each element indicates the size of the Gaussian smoothing filter used for each step. Noise control is paramount in this approach, and we recommend testing first with a single element at a size corresponding to the average number of scans per peak. If the first cycle shows that the noise is well-controlled, multiple cycles could be used. As a rule of thumb, the filter should be reduced by roughly 30% per cycle, and values below five should be used. The width should always be odd for reasons of symmetry (e.g., myVector = [21, 15, 11, 7, 5]).

For more information and additional options, see [mkDerivatives ](mkDerivatives)

## 4. Baseline Correction
### BaselineCorrection
This function has been discontinued and was used in early versions to correct for baseline drift.

## REFERENCES 