<h1 align="center">Convert EDF EEG Data to MNE Raw Format</h1>

<p align="center">
  Converts an EDF EEG recording to MNE-Python raw FIF format with mne.io.read_raw_edf, with a QC report of the channel information.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.637"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.637-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Converts an EDF EEG recording to MNE-Python raw FIF format with mne.io.read_raw_edf, with a QC report of the channel information.**

Reads the EDF (European Data Format) file with `mne.io.read_raw_edf` and re-saves it as `raw.fif`, the standard MNE raw format used by the downstream brainlife MNE apps. It also writes an HTML report with a raw data summary and the channel information (`report.html`) and a `product.json` summary of the recording. Use it as the import step for EDF EEG data before MNE-based processing.

| | |
|---|---|
| **Inputs** | `neuro/eeg/edf` |
| **Outputs** | `neuro/meeg/mne/raw` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.637](https://doi.org/10.25663/brainlife.app.637) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `edf` | `neuro/eeg/edf` | yes | EEG recording in European Data Format (`.edf`). Only the `.edf` file is read. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tags `eeg`, `edf`, `converted`) | Converted data (`raw.fif`). |
| `out_report` | `report/html` | HTML QC report (`report.html`) with a raw data summary and the channel information. |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.637](https://doi.org/10.25663/brainlife.app.637), select a `neuro/eeg/edf` dataset from your project as the `edf` input and press **Execute**. The converted data are saved to your project as `neuro/meeg/mne/raw` (`raw.fif`). The QC report `out_report/report.html` and `product.json` are written in the task's working directory; the report is not a registered output, so it is not saved to the project as a dataset.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in `brainlifemeeg/mne:1.12.1`.

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/edf2mne.git
   cd edf2mne
   ```

2. Create `config.json` with the path of your EDF file:

   ```json
   {
       "edf": "/path/to/sub-01_task-example_eeg.edf"
   }
   ```

3. Run `./main`.

## Configuration Parameters

The App has a single config key, the required input `edf` described under Inputs above; it has no processing parameters.

| key | type | default | description |
|---|---|---|---|
| `edf` | string | required | Path to the EEG recording in European Data Format (`.edf`), read with `mne.io.read_raw_edf`. |

## Local Testing

With `config.json` in place (see above), the script can also be run directly in an environment that has MNE-Python installed:

```bash
python3 main.py
```

## Technical Details

- The file is read with `mne.io.read_raw_edf(fname)`, i.e. with MNE defaults: no channel-type, montage, channel-exclusion or preloading argument is passed, and the data are not filtered or otherwise modified before being saved as `out_dir/raw.fif`.
- The report (`out_report/report.html`) contains the raw-data summary and the channel information (`raw.info`); `product.json` holds an info message and the channel information of the converted recording.
- The `neuro/eeg/edf` datatype can also carry BIDS sidecars (channels, electrodes, coordinate system, events); this App reads only the `edf` file.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Convert EDF EEG Data to MNE Raw Format. brainlife.io App. [doi:10.25663/brainlife.app.637](https://doi.org/10.25663/brainlife.app.637)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
