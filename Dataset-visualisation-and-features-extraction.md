## Dataset visualisation and feature extraction

Finnee2024 provides dedicated classes and functions to visualise MS¹ data at different stages of the workflow, from individual scans and profiles to regions of interest (ROIs) and their associated peaks.[file:94][file:95] Visual inspection is tightly integrated with feature extraction so that profiles, spectra, ROIs, and peak lists can be explored interactively in MATLAB.

---

### 1. Visualising individual scans

Individual MS¹ scans are read from a given dataset with the `getScan` method of the `Finnee` object.[file:93] The method loads scan‑level metadata (time, base peak, total ion current) from `Profiles.dat` and the corresponding profile spectrum from the binary `Scan#N.dat` file.[file:93]

> scan = myFinnee.getScan(dts, scanNbr); % Read scan 'scanNbr' from dataset 'dts'

> xy = scan.XY; % [m/z, intensity] matrix

The returned `scan` structure typically contains fields such as:

- `scan.Index`: scan number within the dataset.  
- `scan.Time`: scan acquisition time.  
- `scan.BP` / `scan.TI`: base peak and total ion profile values for that scan.  
- `scan.XY`: two‑column matrix `[m/z, intensity]` representing the MS¹ spectrum.[file:93]  

This spectrum can then be wrapped in a `Spectrum` object and plotted (see below) or used directly for custom processing.

---

### 2. Visualising profiles

In Finnee, a `Profile` is a MATLAB class that represents and plots a 2D trace, such as a chromatogram, electropherogram, or any other intensity‑versus‑axis signal.[file:98] It stores the x‑ and y‑axis metadata (labels, units, formatting), the underlying data matrix \([x, y]\), and additional information needed to display and export the trace.

Concretely, the `Profile` class:

- Encapsulates a trace with properties `Title`, `FigureTitle`, `TraceType`, `AxisX`, `AxisY`, `Precision`, `Data`, and `AditionalInformation`.[file:98]  
- Provides a constructor `Profile(infoTrc, data2write)` that builds a profile from axis/trace metadata (`infoTrc`) and a data matrix, defaulting to an empty `'EMP'` trace when no data are provided or when `data2write` is empty. 
- Exposes a dependent property `InfoTrc` to recover the original trace description (axes, labels, path to Finnee file, storage location, additional parameters, and precision) when needed for further processing or plotting.

Profiles are either created and stored when generating new datasets (e.g. TIP/BPP) or can be constructed on demand from any dataset.[file:94] They can be obtained using the function:

> prf = myFinnee.getProfile(dts, type);

or built from arbitrary regions in the time–m/z space using:

> prf = myFinnee.mkProfile(dts, [mz_start mz_end], [time_start time_end]);

---

#### 2.1. `getProfile(dts, type)`

`getProfile` returns predefined profiles for a given dataset `dts`, based on summary information stored in `infoDataset.mat` and `Profiles.dat`. Typical values for `type` correspond to common profiles such as: 

- `'Total_Ions_Profile '` – TIP (signal summed over all m/z for each scan).  
- `'Base_Peak_Profile '` – BPP (maximum intensity over all m/z for each scan).  
- Instrument‑specific or user‑defined profiles derived from columns in `Profiles.dat` 
the command ´myFinnee.getProfile(dts, '?')´ give a list of the profile already stored in the dataset

Usage example:

> % Total ion profile for dataset 2

> prf = myFinnee.getProfile(2, 'Total_Ions_Profile');

> % Visualise

> prf.plot();

Internally, `getProfile`:

- Reads `infoDataset.Profiles` descriptors (column names, units, formatting) and the corresponding numeric matrix from `Profiles.dat`.
- Builds a two‑column matrix `[x, y]`, where `x` is typically `Scan_Time` and `y` is the selected profile (TIP, BPP, etc.).  
- Constructs a `Profile` object with properly labelled axes and returns it.

---

#### 2.2. `mkProfile(dts, [mz_start mz_end], [time_start time_end])`

`mkProfile` creates a custom profile by integrating MS¹ signal over a user‑defined m/z and time window within dataset `dts`. This is useful to inspect targeted regions, validate ROIs, or derive extracted ion profiles not pre‑stored in `Profiles.dat`.

Typical usage:

> % Build an extracted profile between 305.01–305.02 m/z over the full time range

> prf = myFinnee.mkProfile(2, [305.01–305.02], [0 inf]);

> % Zoomed profile around a chromatographic region

> prf_zoom = myFinnee.mkProfile(2, [305.01–305.02], [5 10]);

> % Visualise

> prf.plot();

**mkProfile only works for datasets where scan are interpolated to a master mz axis**

Conceptually, `mkProfile`:

- Identifies scans whose acquisition times fall in `[time_start, time_end]`.  
- For each selected scan, reads the corresponding `Scan#N.dat`, restricts to m/z in `[mz_start, mz_end]`, and summarises intensities (e.g. sum and max).  
- Builds a `[time, intensity]` matrix and wraps it into a `Profile` object with appropriate axis labels and units.

This function provides a bridge between the 2D time–m/z data and 1D traces suitable for detailed visual inspection and peak analysis.

---

#### 2.3. Functions and data linked to the `Profile` class

Once a `Profile` object is available (from `getProfile`, `mkProfile`, or constructed manually), several tools support its visualisation and analysis.

- **Interactive plotting**

  The `plot` method of `Profile` opens an interactive figure with:

  - Data cursor support (displaying x and y with appropriate formats defined by `AxisX.fo` and `AxisY.fo`).  
  - A context‑menu entry **ExportObj**, which exports the current `Profile` object as `currentTrace` in the MATLAB base workspace for further manipulation.[file:92][file:98]  

> prf.plot; % Interactive profile plot

> % In the figure, right‑click → ExportObj → variable 'currentTrace' in base workspace

- **Accessing raw profile data**

The underlying data are stored in `prf.Data` as a two‑column matrix, and metadata in `prf.AxisX`, `prf.AxisY`, and `prf.AditionalInformation`.

> xy = prf.Data; % [x, y] matrix

> xLabel = prf.AxisX.Label;

> yLabel = prf.AxisY.Label;


- **Peak‑level analysis with `analyzeMe`**

Profile objects (or any structure with a `.Data` field containing `[x, y]`) can be passed to `analyzeMe` for baseline correction, noise estimation, and peak detection

> ptsPerPeak = 20; % Approximate points per peak

> Result = analyzeMe(prf, ptsPerPeak, 'S2N', 10, 'display', 'on');

`analyzeMe` returns:

- `Result.SpikeNoise`: an estimate of spike noise from very short non‑zero segments.  
- `Result.Part{ii}`: baseline‑corrected and smoothed profile segments with local noise estimates.
- `Result.Peaks`: a table describing detected peaks (apex time, max intensity, start/end times, chromatographic moments M0–M3), enabling numerical characterisation of features in the profile.

Together, `getProfile`, `mkProfile`, `Profile.plot`, and `analyzeMe` provide a complete pathway from global dataset information to detailed, profile‑level visualisation and quantitative peak extraction.

### 3. Visualising spectra

While `Profile` objects are used for 1D traces (e.g. chromatograms, TIP, BPP), the `Spectrum` class represents 1D MS spectra (intensity as a function of m/z) with full axis metadata and plotting/processing capabilities. Spectra are typically derived from individual scans (via `getScan`), from spectrum‑level summaries stored in `Spectra.dat`, or from user‑defined time and m/z windows using helper methods of the `Finnee` object.

In Finnee, a `Spectrum` is a MATLAB class that stores the x‑ and y‑axis metadata (labels, units, formatting), the underlying data matrix \([m/z, intensity]\), and additional information needed to display and export the spectrum.

Concretely, the `Spectrum` class:

- Encapsulates a spectrum with properties `Title`, `FigureTitle`, `TraceType`, `AxisX`, `AxisY`, `Data`, `AditionalInformation`, and `Precision`.
- Provides a constructor `Spectrum(infoTrc, data2write)` that builds a spectrum from axis/trace metadata (`infoTrc`) and a data matrix, defaulting to an empty `'EMP'` trace when no data are provided or when `data2write` is empty.
- Exposes a dependent property `InfoTrc` to recover the original trace description (axes, labels, path to the Finnee file, storage location, additional parameters, and precision) when needed for further processing or plotting.

---

#### 3.1. `getSpectrum(dts, type)`

`getSpectrum` (method of the `Finnee` object) returns predefined spectra for a given dataset `dts`, based on spectrum‑level summaries stored in `Spectra.dat` and described in `infoDataset.Spectra`. **The getSpectrum only exists when scans have been interpolated to a common mz axis.** Typical values for `type` correspond to:

- `'Total_Intensity_Spectrum'` – Total Intensity Spectrum: sum of intensities over all scans for each m/z.  
- `'Base_Intensity_Spectrum '` – Base Intensity Spectrum: maximum intensity over all scans for each m/z.  
- `'Average_Intensity '` – Mean Intensity Spectrum: maximum intensity over all scans for each m/z.  

Conceptually, `getSpectrum`:
- Loads `infoDataset.mat` and `Spectra.dat` for dataset `dts`, and converts the binary `Spectra` matrix into a MATLAB table with named columns (including the `"m/z axis"` column).
- Selects the appropriate column(s) according to `type` (e.g. TIS or BIS) and builds a two‑column `[m/z, intensity]` matrix.  
- Creates a `Spectrum` object with axis labels and units inherited from the dataset label structure (`infoDataset.Label.AxisY` and `infoDataset.Label.AxisZ`).

Example usage:

> % Total intensity spectrum for dataset 2

> sp = myFinnee.getSpectrum(2, 'Total_Intensity_Spectrum');

> % Visualise

> sp.plot;


This provides a quick way to inspect global spectral patterns and identify m/z ranges of interest before more targeted processing.

---

#### 3.2. `mkSpectrum(dts, [mz_start mz_end], [time_start time_end])`

`mkSpectrum` creates an averaged spectrum over a user‑defined time window `TmLim = [time_start, time_end]` and m/z range `mzInt = [mz_start, mz_end]` within dataset `dts`. It relies on the existence of a master mz axis for the dataset and on the per‑scan binary files in `Scans/`.

Internally, `mkSpectrum`:

- Loads `infoDataset.mat`, `Profiles.dat`, and `Spectra.dat` to access scan times and the master mz axis (stored in `MasterMZAxis.dat`).[file:94]  
- Identifies the first and last scans whose acquisition times fall inside `TmLim`, then loops over these scans, reading each `Scan#N.dat` and accumulating intensity into an `XY` matrix built on the master mz axis.[file:94]  
- Restricts the result to `mzInt`, normalises by the number of scans (to obtain an average spectrum), and removes leading/trailing regions with zero total intensity.[file:94]  
- Wraps the resulting \([m/z, intensity]\) matrix into a `Spectrum` object, with metadata (title, axis labels, units) constructed from the dataset label structure and stored as `AdiPrm.Finnee` fields for traceability.[file:94][file:96]  

Typical usage:

> % Average spectrum between 5 and 10 minutes over the full m/z range

> sp = myFinnee.mkSpectrum(1, [0 inf], [5 10]);

> % Average spectrum between 300–500 m/z over the full time range

> sp_mz = myFinnee.mkSpectrum(1, [300 500], [0 inf]);

> % Visualise

> sp.plot();

The spectrum title records the dataset index and time window, making it easy to trace where the spectrum comes from when exporting or saving the object.

---

#### 3.3. Building spectra directly from scans

In addition to `getSpectrum` and `mkSpectrum`, spectra can be constructed directly from individual scans returned by `getScan`.

> scan = myFinnee.getScan(dts, scanNbr); % scan.XY = [m/z, intensity]

> infoTrc.Title = sprintf('Scan %d – dataset %d', scan.Index, dts);

> infoTrc.FT = myFinnee.FileID;

> infoTrc.TT = 'MS1';

> infoTrc.AxisX = struct('Label','m/z','Unit','Da','fo','%0.4f');

> infoTrc.AxisY = struct('Label','Intensity','Unit','a.u.','fo','%0.2f');

> infoTrc.AdiPrm = struct();

> sp = Spectrum(infoTrc, scan.XY);

> sp.plot();

This pattern is useful for inspecting specific time points or validating individual scans involved in ROIs or features.

---

#### 3.4. Plotting spectra

The `plot` method of `Spectrum` opens an interactive figure with:

- Data cursor support, displaying m/z and intensity using formatting defined by `AxisX.fo` and `AxisY.fo`.[file:97]  
- A context‑menu entry **ExportObj**, which exports the current `Spectrum` object as `currentTrace` in the MATLAB base workspace for further manipulation.  

> sp.plot; % Interactive spectrum plot

>>> % Right‑click → ExportObj → 'currentTrace' in base workspace

This interactivity makes it straightforward to explore isotopic patterns, adducts, and overlapping peaks, then hand off the selected spectrum to other MATLAB tools.

---

#### 3.5. Centroiding spectra with `mkCentroid`

The `mkCentroid` function operates on a `Spectrum` object to produce a centroided version of the MS¹ spectrum based on local maxima.[file:99] It searches for maxima within a sliding window in the `[m/z, intensity]` data and returns the centroid positions and intensities.

> MScentroid = mkCentroid(sp, wdw);

- `sp` is a `Spectrum` object; `sp.Data` must contain the profile spectrum as `[m/z, intensity]`.  
- `wdw` is the half‑window size used for `LocalMaxima` (default `2` if omitted).[file:99]  
- `MScentroid` is an array of centroided peaks (m/z and intensity) as returned by `LocalMaxima`.[file:99]  

This function is useful when profile data need to be converted to a centroid‑like representation for comparison with other tools or for exporting peak lists.
