# Finnee Functionalities

Finnee 2024 offers a range of functionalities to enable detailed, accurate, untargeted analysis of LC-HRMS<sup>1</sup> datasets acquired as continuous profile scans. It combines advanced data transformation methods, noise-reduction algorithms, and machine-learning-based feature filtering to produce reliable feature lists and meaningful biological insights. Like most MATLAB toolboxes, Finnee 2024 uses functions that will perform specific tasks. In this part, we will describe the "Global" functions that will transform all MS spectra from a complete experiment. In Finnee, MS spectra from a single run are organized into datasets, each containing all spectra after a given transformation. A global function will transform all MS scans from one dataset and save them in a new dataset. One of the strengths of Finnee lies in this multi-step data transformation pipeline, which improves the quality of raw spectral data and prepares it for feature extraction and statistical analysis. It facilitates parallelism and enables control over data integrity after each transformation.

---

## 1. The Finnee constructor method

To start using Finnee in MATLAB, create the main Finnee object by running:

       `myFinnee = Finnee;` 

This initializes the toolbox and sets up the environment for subsequent data processing.

For more information, see 

[Finnee constructor method](Finnee-constructor-method)