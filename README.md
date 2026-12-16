[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001483-blue)](https://doi.org/10.82901/nemar.nm001483)

# Data underlying the publication "Detecting Fear of Heights Response to a Virtual Reality Environment Using Functional Near-Infrared Spectroscopy"

NEMAR copy of a public fNIRS data release studying fear of heights in VR, converted to BIDS-NIRS.

## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds preprocessed/epoched trial segments (10 trials per participant, 5 ground, 5 height x 27 channels x 300 samples HbO/HbR, 30 s at 10 Hz), not raw continuous recordings.

## Original description

Data underlying the publication "Detecting Fear of Heights Response to a Virtual Reality Environment Using Functional Near-Infrared Spectroscopy" - fNIRS data from 29 participants exposed to ground vs height VR conditions.

## Citation and contact

Thammasan, Nattapong, Poel, Mannes. Data underlying the publication "Detecting Fear of Heights Response to a Virtual Reality Environment Using Functional Near-Infrared Spectroscopy". 4TU DOI 10.4121/17302865.v1, paper doi:10.3389/fcomp.2021.652550.

## Source

- Repository: 4TU, DOI 10.4121/17302865.v1, version 1
- URL: https://data.4tu.nl/articles/_/17302865/1
- Creators: Thammasan, Nattapong; Poel, Mannes
- Licence: CC0-1.0

## Licence and ethics status (2026-12-15)

- Licence: CC0-1.0 (matching upstream).
- Ethics: The study was approved by the Ethics Committee of the Faculty of Electrical Engineering, Mathematics and Computer Science, University of Twente (reference number: RP 2020-76).

## At a glance

- 29 participants; 289 SNIRF recordings; tasks ground vs height VR; sampling 10.0 Hz; device Artinis Brite 24; 54 NIRSCWBO/NIRSCWHBR channels per rec, epoched 30 s trials.

## Contents of this copy

- Recordings converted: 289 SNIRF recordings from 29 participants, 2.408 h total.
- Tasks: ground and height VR conditions.
- Channels: 54 per recording (27 HbO, 27 HbR) in uM units (channels.tsv units uM as in files).

## Participants

- participants.tsv lists 29 participants.

## Conversion

- Released derivative files (trial segments) converted unchanged to BIDS-NIRS SNIRF; no additional filtering.
- Paper Section 2.4.1 describes original processing: channels with severe motion artifacts or without cardiac cycles excluded, TDDR motion correction, removal of channels with positive HbO/HbR correlation, 3rd-order Butterworth band-pass 0.01-0.1 Hz, then trials separated and baseline adjusted. Continuous recordings and 20-s rest not in release.

## Ethics

The study was approved by the Ethics Committee of the Faculty of Electrical Engineering, Mathematics and Computer Science, University of Twente (reference number: RP 2020-76).

## License

CC0-1.0, see LICENSE file.

## What was left out

- Upstream record additional files: CSVs, METADATA.txt, README.txt, Optode.JPG were left out as they are not BIDS recordings; they remain available from 4TU.
