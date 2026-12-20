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

Each `*_channels.tsv` file lists 322 rows: 306 MEG (204 `MEGGRADPLANAR`, 102 `MEGMAG`), 2 EOG, 1 ECG, 12 MISC (11 `IAS*` internal active shielding channels and `SYS201`) and 1 TRIG (`STI101`). In all 34 primary recordings, including `sub-2/ses-1`, the sidecar `*_meg.json` reports `MEGChannelCount: 306`, `EOGChannelCount: 2`, `ECGChannelCount: 1` and `MiscChannelCount: 12` (321 typed channels). Its `TriggerChannelCount` is 0, so the trigger channel `STI101` is listed in `channels.tsv` but not counted in the sidecar. The sampling frequency is 1000 Hz in every sidecar.

## Header anonymisation

In 34 FIF recordings the header fields subject information, measurement date, experimenter, description and project name were removed with MNE-Python and re-read from the rewritten files to confirm. The signal data are unchanged.

## File organisation

- Root: `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, `README.md`, `.bidsignore`.
- `sub-*/ses-*/sub-*_ses-*_scans.tsv`: one row per session, pointing to the MEG file.
- `sub-*/ses-*/meg/`:
  - `sub-*_ses-*_task-bcimici_coordsystem.json`
  - `sub-*_ses-*_task-bcimici_channels.tsv`
  - `sub-*_ses-*_task-bcimici_events.tsv`
  - `sub-*_ses-*_task-bcimici_meg.fif`
  - `sub-*_ses-*_task-bcimici_meg.json`
  - `_anon_sub-*_ses-*_task-bcimici_meg-1.fif` (auxiliary file listed in `.bidsignore`)

The repository holds 68 `.fif` files in total: 34 primary recordings and 34 auxiliary files.

## Citation and contact

Rathee, D., Raza, H., Roy, S., and Prasad, G. (2021). A magnetoencephalography dataset for motor and cognitive imagery-based brain-computer interface. *Scientific Data* 8, 120. https://doi.org/10.1038/s41597-021-00899-7

Dataset: Girijesh Prasad, Sujit Roy, Haider Raza, Dheeraj Rathee. "MEG_BIDS". https://springernature.figshare.com/articles/dataset/MEG_BIDS/14176652. This repository is a BIDS conversion of that upstream release.

## Conversion

The recordings are packaged as BIDS MEG (`DatasetType`: `raw`) with BIDS sidecars. The signal values are not altered.

## Licence and ethics status

- Licence: CC0-1.0, as recorded in `dataset_description.json` and the `LICENSE` file.
- Ethics: the experimental procedures were approved by the University Research Ethics Committee of Ulster University, Northern Ireland, UK (Rathee et al., 2021, https://doi.org/10.1038/s41597-021-00899-7). The approval statement is recorded in `dataset_description.json` as `EthicsApprovals`.

## At a glance

- 17 participants; 34 sessions (2 per participant); 34 primary MEG recordings (task `bcimici`), plus 34 auxiliary files.
- Device (sidecar): Neuromag/Elekta/Megin, 306 MEG channels, 322 channels in total.
- Sampling frequency: 1000 Hz.
- Version: 1.0.3.
