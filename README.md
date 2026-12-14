[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001366-blue)](https://doi.org/10.82901/nemar.nm001366)

# The mpib_ecomp_sourcedata dataset

## What this dataset is

Raw scalp EEG recordings from the eComp experiment conducted at the Max Planck Institute for Human Development (MPIB), Berlin, deposited here as one BIDS EEG dataset (`DatasetType`: `raw`). Participants judged rapid sequences of ten digits (1-9, five in red and five in blue) under two task conditions (single-stream averaging and dual-stream comparison; see the task key below).

This BIDS dataset contains 64 recordings (BrainVision) from 32 participants, 39.9 h of data in total (measured from the file headers). There are no session or run entities: each participant contributes exactly two recordings, one per task. Each recording holds 64 EEG channels plus 2 EOG channels (HEOG, VEOG) and 1 ECG channel (67 channels in total), all sampled at 1000 Hz, as the `channels.tsv` files show.

Participant count: the sourcedata folders hold 32 participants with two task recordings each (64 recordings); the associated paper states that 32 volunteers took part and reports results for the remaining subset after two exclusions, while this conversion keeps every deposited recording, so the tree holds 32 subject labels.


## Citation and contact

Stefan Appelhoff, Ralph Hertwig, Bernhard Spitzer. "The mpib_ecomp_sourcedata dataset". https://doi.org/10.12751/g-node.lir3qw. This deposit is a converted BIDS conversion of that release.

## Source

Upstream record: The mpib_ecomp_sourcedata dataset, https://doi.org/10.12751/g-node.lir3qw (PDDL-1.0), retrieved 2026-12-08. This DOI is the converted GIN release (DataCite version 1.0, 2022); the upstream title and DOI are cited here and in `SourceDatasets`, separately from this deposit.
Associated publication: https://doi.org/10.1101/2022.03.31.486560 (preprint for this record; the record lists it as IsSupplementTo).

Upstream also provides a BIDS formatting of the same experiment (https://doi.org/10.12751/g-node.jtfg5d, 30 participants) and a derivatives record (https://doi.org/10.12751/g-node.9rtg6f). This deposit is converted from the sourcedata record above, which holds all 32 recorded participants in source (BrainVision) format; it does not copy those deposits' file sets.

## What was converted

- Every BrainVision EEG recording in the upstream record was converted: 64 `.vhdr` recordings became 64 BIDS recordings, one per upstream recording. No upstream EEG recording was omitted.
- Subject and task labels come from the upstream DataLad paths (`sub-XX/<task>/sub-XX_stream-<task>.vhdr`): the subject label is the upstream `sub-XX` folder label and the task label is the upstream stream folder/file token. The per-file `*_info.json` subject number and stream field and the `*_beh.tsv` stream column agree with those labels for every recording. Task key: `single` is the single-stream averaging task (judge whether the average of all 10 samples, regardless of colour, was larger or smaller than 5); `dual` is the dual-stream comparison task (judge whether the red or the blue samples had the higher average value), as the associated publication's Experimental design describes them. The stimulus protocols of the two tasks were identical; each participant performed 300 trials per task.
- The event markers of the `.vmrk` files are listed in the `events.tsv` files. Their meanings are the TTL trigger definitions of the experiment code the upstream README and paper cite (eComp experiment code, eComp Experiment Code (Zenodo); trigger table in `ecomp_experiment/define_ttl.py` of that code): for example the new-trial, fixation-offset, digit-onset, response and feedback triggers, with dual-task values offset by 100 relative to single-task values. No marker meaning was invented here.
- Each recording holds 64 EEG channels plus HEOG and VEOG (typed EOG) and ECG (typed ECG), 67 channels in total, as every `channels.tsv` shows. The paper describes the acquisition (64 active actiCap electrodes, BrainAmp DC amplifier, FCz recording reference, 1000 Hz sampling with a 0.016 Hz high-pass and a 450 Hz anti-aliasing low-pass). BrainVision signal samples are copied without filtering, resampling or channel removal, so the deposited sampling rate equals the acquisition rate (1000 Hz). The filtering, ICA and epoching the paper describes were applied upstream only for its analyses and produced the separate derivatives record; they were not applied to these sourcedata signals, which are deposited as recorded.
- Anonymisation edit in BrainVision marker files: the date/time field of the `New Segment` markers was shifted to the NEMAR sanitiser's 1900 base (`19000101000000000000` plus the intra-file offset) in 64 of 127 `New Segment` markers across the `.vmrk` files, because the upstream 1912 anonymised segment dates are still day-level dates for the identifier screen; marker positions, types and descriptions are unchanged.

## What was left out

- Eye-tracking files were not converted: the upstream record holds 64 EyeLink `.edf` files (EyeLink Data Format, not European Data Format; one per EEG recording), which the BrainVision EEG conversion does not carry. Behaviour files were not deposited as files: 64 `*_beh.tsv` trial tables (300 trials each) and 64 per-recording `*_info.json` files defined the labels above, but their trial and demographic values were not carried into this deposit, so `participants.tsv` lists the subject labels only. The upstream root files (`README.md`, `LICENSE`, `datacite.yml`, `CHANGES.txt`) are not deposited as files; the licence and source are cited in the metadata instead. See the upstream record above for those files.

## Licence and ethics

Licence: PDDL-1.0, as stated by the upstream record (the `License` field, this statement and the upstream rights agree).

Ethics approval recorded in `dataset_description.json` (verbatim from the associated publication):

> The study was approved by the ethics committee of the Max Planck Institute for Human Development.

## Licence and ethics status (2026-12-08)

- Licence recorded for this deposit: PDDL-1.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The study was approved by the ethics committee of the Max Planck Institute for Human Development.

## At a glance

- 32 participant(s); 64 EEG recording(s); task(s): dual, single; device (sidecar): Brain Products; sampling 1000.0 Hz.
