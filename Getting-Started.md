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