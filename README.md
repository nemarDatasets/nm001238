[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001238-blue)](https://doi.org/10.82901/nemar.nm001238)

# MEG_BIDS (Prasad et al., 2021)

## What this dataset is

MEG_BIDS is a BIDS raw MEG dataset of 17 healthy participants, each recorded in two sessions on different days, during motor and cognitive imagery tasks for brain-computer interface research. It contains 17 participants (`sub-1` to `sub-20`, with some IDs omitted), 34 sessions (2 sessions per participant) (`ses-1`, `ses-2`), 34 primary BIDS MEG recordings (task `bcimici`), and 34 auxiliary `_anon_sub-*_ses-*_task-bcimici_meg-1.fif` files that `.bidsignore` lists. Source record: https://springernature.figshare.com/articles/dataset/MEG_BIDS/14176652.

## MEG acquisition

- MEG was recorded with a 306-channel Elekta Neuromag system (102 magnetometers and 204 planar gradiometers) at the Northern Ireland Functional Brain Mapping (NIFBM) Facility, Intelligent Systems Research Centre, Ulster University.
- The system sits in a magnetically shielded room with internal active shielding. Participants were screened for ferromagnetic items before entering it.
- Fiducial landmarks (left and right pre-auricular points and nasion), five head position indicator (HPI) coils, and additional scalp points were digitised with a Fastrak Polhemus system. Continuous head position estimation started after 20 s of recording.
- Horizontal and vertical EOG and one ECG channel were recorded alongside the MEG.
- The signals were filtered online at 0.01–300 Hz and sampled at 1 kHz.

The data are organised according to the BIDS specification (http://bids.neuroimaging.io). Analysis code is at https://github.com/sagihaider/MEGBCI2020.git.

## Channels

In 33 of the 34 sessions, each `*_channels.tsv` file lists 322 rows: 306 MEG (204 `MEGGRADPLANAR`, 102 `MEGMAG`), 2 EOG (`EOG001`, `EOG002`), 1 ECG (`ECG003`), 12 MISC (11 `IAS*` internal active shielding channels and `SYS201`) and 1 TRIG (`STI101`), and the sidecar `*_meg.json` reports `MEGChannelCount: 306`, `EOGChannelCount: 2`, `ECGChannelCount: 1` and `MiscChannelCount: 12` (321 typed channels, with `TriggerChannelCount: 0` so `STI101` is listed in `channels.tsv` without being counted in the sidecar). In `sub-2/ses-1`, the FIF recording and `sub-2_ses-1_task-bcimici_channels.tsv` contain 319 channels (306 MEG, 12 MISC and 1 TRIG `STI101`; no EOG or ECG channels are recorded), and `sub-2_ses-1_task-bcimici_meg.json` accordingly reports `MEGChannelCount: 306`, `EOGChannelCount: 0`, `ECGChannelCount: 0` and `MiscChannelCount: 12` (318 typed channels, `TriggerChannelCount: 0`). The sampling frequency is 1000 Hz in every recording and sidecar.

## Header anonymisation

All 68 `.fif` files (the 34 primary `sub-*_ses-*_task-bcimici_meg.fif` files and their 34 split continuation `_anon_sub-*_ses-*_task-bcimici_meg-1.fif` files referenced when recordings exceed the ~2 GiB FIF split limit; combined duration 18.3342 h across the 34 sessions at 1000 Hz) have `subject_info`, `meas_date`, `meas_id.secs`, `experimenter`, `description` and `proj_name` cleared/zeroed, and passed automated header screening with 0 findings. The signal data are unchanged.

## File organisation

- Root: `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`, `.bidsignore`, `.gitattributes`.
- `derivatives/neuralreport/`: `report.html`, `summary.json`, `README.md`, `dataset_description.json` (lightweight MEG quality-control report).
- `sub-*/ses-*/sub-*_ses-*_scans.tsv`: one row per session (`acq_time: n/a`), pointing to the MEG file.
- `sub-*/ses-*/meg/`:
  - `sub-*_ses-*_coordsystem.json`
  - `sub-*_ses-*_task-bcimici_channels.tsv`
  - `sub-*_ses-*_task-bcimici_events.tsv`
  - `sub-*_ses-*_task-bcimici_meg.fif`
  - `sub-*_ses-*_task-bcimici_meg.json`
  - `_anon_sub-*_ses-*_task-bcimici_meg-1.fif` (split continuation FIF file listed in `.bidsignore`)

The repository holds 68 `.fif` files in total: 34 primary files and 34 split continuation files.

## Citation and contact

Rathee, D., Raza, H., Roy, S., and Prasad, G. (2021). A magnetoencephalography dataset for motor and cognitive imagery-based brain-computer interface. *Scientific Data* 8, 120. https://doi.org/10.1038/s41597-021-00899-7

Dataset: Girijesh Prasad, Sujit Roy, Haider Raza, Dheeraj Rathee. "MEG_BIDS". https://springernature.figshare.com/articles/dataset/MEG_BIDS/14176652. This repository is a BIDS conversion of that upstream release.

## Conversion

The recordings are packaged as BIDS MEG (`DatasetType`: `raw`) with BIDS sidecars. The signal values are not altered.

## Licence and ethics status

- Licence: CC0-1.0, as recorded in `dataset_description.json` and the `LICENSE` file.
- Ethics: the experimental procedures were approved by the University Research Ethics Committee of Ulster University, Northern Ireland, UK (Rathee et al., 2021, https://doi.org/10.1038/s41597-021-00899-7). The approval statement is recorded in `dataset_description.json` as `EthicsApprovals`.

## At a glance

- 17 participants (`sub-1` to `sub-20`, omitting `sub-5`, `sub-8`, `sub-10`); 34 sessions (2 per participant); 34 primary MEG recordings (task `bcimici`) plus 34 split continuation FIF files (68 `.fif` files total; 18.3342 h combined duration).
- Device (sidecar): Neuromag/Elekta/Megin, 306 MEG channels, 318 typed (319 total) channels in `sub-2/ses-1` and 321 typed (322 total) channels in the other 33 sessions.
- Sampling frequency: 1000 Hz.
- Version: 1.0.4.
