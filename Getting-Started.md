# Getting Started with Finnee 2024

Finnee 2024 is a Matlab toolbox designed for untargeted analysis of LC-HRMS datasets with MS1 scans acquired as continuous profile scans. This toolbox improves feature extraction accuracy by working on profile scan data as opposed to centroid scans, which often leads to lost information. Finnee 2024 is optimized to process large-scale metabolomics datasets efficiently and supports parallel processing.

Before starting your analysis, it is important to understand the required data format and how to convert your raw data accordingly.

## mzML File Format

### What is mzML?

The **mzML** file format is an open, XML-based standard format for MS (mass spectrometry) data developed by the Proteomics Standards Initiative. It stores raw spectral data along with detailed metadata describing the instrument, acquisition methods, and scan properties.

### Why mzML for Finnee 2024?

- mzML supports both **profile** and **centroid** spectral data; however, Finnee 2024 works best with **profile data** because it preserves the full high-resolution spectrum by recording multiple data points per ion peak.
- The format is vendor-neutral and widely supported by many MS software tools.
- Using mzML ensures your data can be easily shared and reproducibly analyzed.

### Key Features of mzML

- XML structure allowing extensibility and rich metadata annotation.
- Supports binary encoding for efficient storage of spectral data.
- Compatible with spectral processing tools and pipelines.

## Conversion to mzML Using msConvert

### Why Convert to mzML?

Most mass spectrometers output raw data in proprietary formats (`.raw`, `.wiff`, `.d`, etc.) that are not compatible with Finnee 2024. Hence, converting these files into mzML is a required first step in the analysis workflow.

### About msConvert

**msConvert** is a free, open-source conversion tool from the ProteoWizard software suite that converts proprietary raw MS data files into open formats including mzML.

### Installation

- Download ProteoWizard from the official website: https://proteowizard.sourceforge.io/download.html
- Follow installation instructions based on your operating system.

### Using msConvert

You can run msConvert via:
- **Graphical User Interface (GUI):** Easy for beginners with menus to select files, choose output formats, and apply filters.
- **Command Line Interface (CLI):** Suitable for batch processing or scripting.

### Recommended Settings for Finnee 2024

- **Keep profile data:** Do not centroid scanning data during conversion to preserve raw profile information.
- **Apply peak picking** NONE; Finnee 2024 processes profile scans directly.
- Preserve full metadata for reproducibility.

### Additional Tips

- Validate converted mzML files with visualization tools such as MSConvert GUI or Skyline to ensure data integrity.
- Consistently name your mzML files for easy batch processing.

# Data Architecture of Finnee 2024

Finnee 2024 has been designed around key objectives of transparency, error analysis, and flexibility for untargeted analysis of LC-HRMS MS1 datasets acquired as profile scans. Its data architecture is optimized to process large-scale metabolomics datasets while preserving high-resolution profile information and allowing independent parallel processing of files.

## Core Data Structure Overview

For each raw mzML input file, Finnee creates a dedicated folder named by the user with the extension `.fin`. Inside this folder, the main components include:

- `AcquisitionData.mat`: Contains all metadata from the original mzML acquisition file.
- `myFinnee.mat`: A Matlab object that archives all transformations applied to the original data and stores processing parameters.

Within the `.fin` folder, a subfolder `Dataset1` holds the data related to the original MS scans as acquired by the instrument:

- `infoDataset.mat`: Contains dataset metadata (creation date, creation options, labels, units) and information needed to load binary spectral data.
- `Profiles.dat`: Binary file storing profile scan data of all MS scans with descriptors for each scan (total intensity, maximum intensity), enabling derivation of total ion profile (TIP) and base peak profile (BPP).
- `Scans/`: Subfolder containing individual binary files `ScanX.dat`, each representing an individual MS scan with size info stored in `Profiles.dat` for rapid access.

This modular structure allows efficient access and processing of profile scan data by files, minimizing memory needs and facilitating independent file operations.

## Key Data Transformations and Datasets

Finnee uses a series of datasets representing different stages of data processing. Each transformation step creates a new dataset folder (`Dataset2`, `Dataset3`, etc.) with the same internal file structure as `Dataset1`, allowing comparisons between stages and assessment of data loss.

### Dataset1: Raw MS Scans

- Contains unprocessed profile scan data as recorded by the instrument.
- Provides the starting point with scan metadata and intensity profiles.

### Dataset2: Interpolation to Master m/z Axis

The main novelty of Finnee 2024 is the generation of a **master m/z axis**, derived from the scan containing the most spectral information. The algorithm:

- Determines m/z intervals through polynomial fitting based on experimental data.
- Generates a complete, uniform m/z axis with hundreds of thousands of points.
- Interpolates all MS1 scans onto this master m/z axis using linear spline interpolation.

Advantages of Dataset2:

- Ensures all spectra share the same m/z axis, facilitating comparisons.
- Maintains profile resolution without relying on bucketing approaches.
- Enables extraction of "Single m/z profiles" (SmzP), representing intensity variation at a specific m/z over time.

New files exclusive to Dataset2 include:

- `Spectra.dat`: Stores spectral data by m/z axis.
- Descriptors like Total Intensity Spectra (TIS) and Base Intensity Spectra (BIS) to help identify relevant SmzP.

### Dataset3: Baseline Drift Correction

- Corrects baseline drift in selected SmzP using asymmetrically reweighted penalized least squares smoothing (arPLS).
- Estimates background noise for each m/z.
- Reduces intensity baseline artifacts, improving signal quality.

### Dataset4: Noise Removal

- Optimized algorithm sets intensities below noise thresholds to zero across m/z and time dimensions.
- Results in significant data size reduction (e.g., dataset shrunk from ~997MB to ~314MB) without losing crucial information.
- Enhances peak detection and reduces false positives.

## Region of Interest (ROI) Extraction and Feature List

- ROIs are defined as continuous areas in the m/z-time intensity space surrounded by zero-intensity borders.
- Each ROI is saved as a binary matrix and accompanied by descriptors for quality assessment.
- Users can label ROIs interactively to train a random forest machine learning model to filter noisy or irrelevant ROIs.
- Individual chromatographic features (peaks) are extracted from ROIs with calculated metrics like peak volume, accurate m/z centroid, retention time, and peak variance.

## Project-Level Structure and Validation

- Multiple `.fin` files related to a study are linked to a **Master Finnee** object managing references and processed data locations.
- Feature lists across files are aligned to quantify metabolite variations between samples or conditions.
- Validated with benchmark Orbitrap datasets, Finnee 2024 detects and quantifies a high number of features in line with leading software packages.

This structured, modular architecture combined with advanced data interpolation and processing algorithms allows Finnee 2024 to efficiently analyze large high-resolution LC-HRMS datasets with improved accuracy and transparency.