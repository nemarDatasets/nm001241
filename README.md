[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001241-blue)](https://doi.org/10.82901/nemar.nm001241)

# [Data] EEG-decodability of facial expressions and their stereoscopic depth cues in immersive virtual reality

Source repository: https://edmond.mpg.de/dataset.xhtml?persistentId=doi:10.17617/3.cq2vxx (DOI: 10.17617/3.cq2vxx). Licence: CC0-1.0.
Associated publication: Klotzsche et al. (2025), eLife (DOI: 10.7554/eLife.108933; bioRxiv 10.1101/2025.08.18.670974).

This derivative BIDS EEG dataset contains 500 Hz BrainVision recordings (64 channels per recording: 60 EEG electrodes referenced to FCz with FPz ground plus 4 EOG channels LO1, LO2, IO1, IO2; hardware low-pass filter 131 Hz) from 33 healthy adult participants (51.0858 hours total) viewing monoscopic and stereoscopic emotional facial expressions in immersive VR. Per the upstream Edmond deposit (`README.txt` and `eioe/vr2f` `clean_raws.py`), `data/eeg/00_raw_fif/` is the authors' minimally cleansed continuous raw EEG cohort (concatenating multi-part runs for S02/S34, removing broken acquisition triggers, renaming facial EOG channels, and attaching the `easycap-M1` montage; S09 had incomplete data upstream and was excluded by the authors).

## Scope
All 33 EEG recordings present in `data/eeg/00_raw_fif/` (`VR2FEM_S01`–`VR2FEM_S08`, `VR2FEM_S10`–`VR2FEM_S34`) are converted to BrainVision BIDS with behavioral metadata from `MainTask/Unity/S001/trial_results.csv`. Epoched/ICA/AutoReject/decoding derivatives (`01_epo/`, `02_ica/`, `03_ar/`, `04_decod/`) and raw Unity eye-tracking/motion trackers are omitted and remain available on Edmond.

## Label Key
- `task-faces`: Immersive VR facial expression recognition task across neutral, happy, angry, and surprised expressions in monoscopic and stereoscopic depth conditions.

## Derivatives (NeuralReport QC)
- `derivatives/neuralreport/`: automated EEG quality control and feasibility summary (`README.md`, `dataset_description.json`, sanitized inline-SVG `report.html`, and `summary.json`) generated during curation (`NeuralReport` light tier). This directory is not part of the upstream Edmond deposit.

## Ethics
The study was approved by the ethics committee of the Department of Psychology at the Humboldt-Universität zu Berlin and participants provided their written consent prior to participation.

## Conversion Notes
- Converted `data/eeg/00_raw_fif/VR2FEM_S*-raw.fif` to BrainVision BIDS (`500 Hz`), scrubbed `meas_date`/`acq_time`, and aligned `trial_results.csv` columns onto 3-digit face onset triggers (`Stimulus/S111`–`Stimulus/S234`).
- For `sub-S03`, `sub-S06`, `sub-S19`, `sub-S23` and `sub-S32` the recording holds 741 face triggers against 744 rows in `trial_results.csv` (3 trials per subject have no trigger in the upstream `00_raw_fif` file). Rows were aligned by sequence-matching the 3-digit trigger codes to the CSV `marker` column and confirmed against CSV `start_time` intervals; the 3 unmatched CSV trials per subject are not represented in `*_events.tsv`.

## Authors
`Authors` in dataset_description.json lists Felix Klotzsche, matching the sole creator listed on the Edmond v1.0 and DataCite records for 10.17617/3.cq2vxx. Separately, the associated paper (eLife 108933) has seven authors: Klotzsche, Nasim, Hofmann, Villringer, Nikulin, Sommer and Gaebler.

## Event markers
All marker strings found in the recordings are listed in `events.json`. Meanings for `Stimulus/S 11`, `S 13`, `S 14`, `S 15`, `S 16` and the face codes `S111`-`S234` come from upstream `data/eeg/00_raw_fif/README.md`. The upstream `data/Subjects/README.md` gives a different order for marker digit 3 (2 angry, 3 happy); this dataset follows `00_raw_fif/README.md`. Rare codes (`S 1`, `S 3`, `S 7`, `S 8`, `S 10`, `S 69`, `S103`, `Master/M  1`, `SyncOn`, `SyncOff`) are kept as recorded and marked as undocumented. `NewSegment_LostSamples: N` markers are recorder segment boundaries with a sample-loss count; two values (1341126662 in sub-S33, 1363214336 in sub-S32) are implausibly large and are kept verbatim.

## Participants
From eLife 108933: all enrolled volunteers were healthy, young, female adults (thirty-four recruited; age: M = 26.65, SD = 4.56, five left-handed). This BIDS release contains all 33 participants included in the EEG analyses (S09 was excluded upstream due to incomplete recordings; an eye-tracking control subset of seventeen cases with usable gaze data is omitted here).

See `sourcedata/README` for the upstream files used and omitted.

## File organization

- `dataset_description.json`, `CHANGES`, `LICENSE`, `README.md`, `events.json`, `participants.tsv`, `participants.json`: BIDS root metadata, official CC0-1.0 license text, shared event definitions, and participant table for all 33 included subjects (`sub-S01`–`sub-S08`, `sub-S10`–`sub-S34`).
- `sub-SXX/sub-SXX_scans.tsv` and `sub-SXX/eeg/`: Per-subject continuous BrainVision EEG recordings (33 recordings, 64 channels per recording at 500 Hz) with `.vhdr`, `.vmrk`, `.eeg`, `*_eeg.json`, `*_channels.tsv`, `*_events.tsv`, and `*_space-CapTrak_electrodes.{tsv,json}` / `*_coordsystem.json`.
- `sourcedata/README`: Inventory of upstream Edmond files used and omitted.
- `derivatives/neuralreport/`: Automated NeuralReport QC outputs generated during curation, not part of the upstream Edmond release.
