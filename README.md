[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001672-blue)](https://doi.org/10.82901/nemar.nm001672)

# Naturalistic Music EEG Dataset - Hindi (NMED-H)

Naturalistic Music EEG Dataset - Hindi (NMED-H) is a derivative BIDS conversion of the minimally preprocessed continuous EEG recordings in source release 2.3.0.

## Scope

This conversion includes all 97 continuous MATLAB recordings from the four `RawEEG_individualRecordings_{1,2,3,4}.zip` archives, representing 48 distinct participants. The separately downloadable example `S1_1_raw.mat` duplicates a recording in those archives and was not converted a second time. The upstream clean/epoched EEG archives, RCA spatial-filter outputs, aggregate behavioral files, stimulus-assignment file, documentation PDF, and copyrighted song stimuli are not included. No participant crosswalk is distributed.

The source calls these files raw EEG, but they were already zero-phase bandpass filtered from 0.3 to 50 Hz and downsampled from the 1 kHz acquisition rate to 125 Hz using EGI Net Station Waveform Tools. This deposit is therefore labeled as a derivative. No further signal filtering, rereferencing, interpolation, or resampling was performed during BIDS conversion. Header-measured duration is 32.392144 hours.

## Participants and recordings

The tree has one `sub-` label for each of the 48 usable participants described upstream. Source labels range from S1 to S58 because ten collected participants were excluded upstream; gaps are preserved and do not indicate missing converted recordings. Each participant normally has `ses-first` and `ses-second`, corresponding to the source's first and second experimental recordings. Participant S15 has `ses-first`, `ses-secondparta`, and `ses-secondpartb` because the source split its second block: part A contains a complete first trial and an incomplete second trial, while part B contains complete trials 2–4. The incomplete source segment is retained because it is part of the deposited continuous recording.

## Signals and events

Every recording contains 129 rows at 125 Hz: E1–E128 plus E129, the vertex reference row deposited upstream as zeros. Values in the MATLAB `X` arrays are microvolts and are stored as microvolt-scaled BrainVision EEG. The acquisition used EGI GES 300 / Net Amps 300 equipment and 128-channel HCGSN 110 or 130 nets with vertex reference. No source coordinate file distinguishes the net used by each participant, so electrode coordinates are not asserted here.

The BIDS task label `music` denotes attentive listening to the assigned full-length Hindi pop songs and subsequent ratings. Session labels preserve the source's first/second recording terminology. Events come from `DIN_1`: upstream 1 kHz onset samples were divided by eight as instructed by the source README. Trigger codes 21–24 are intact songs 1–4, 25–28 reversed songs 1–4, 29–32 phase-scrambled songs 1–4, and 33–36 measure-shuffled songs 1–4. Code 128 is an audio-channel timing click; codes 1–9 are rating responses; code 10 is the spacebar; and code 11 marks the start of ratings. Any other retained code is labeled only by its upstream numeric value because its meaning was not documented upstream.

## Source, rights, and ethics

Source: `10.25740/sd922db3535`, immutable record URL `https://purl.stanford.edu/sd922db3535/version/1`, release 2.3.0. The source record is licensed under Creative Commons Attribution 3.0 (CC BY 3.0); the converted files retain that license.

The release-linked paper states exactly: “This research was approved by the Stanford University Institutional Review Board. All participants delivered written informed consent prior to completing any experimental interventions.”

Paper: Kaneshiro et al. (2020), *Natural Music Evokes Correlated EEG Responses Reflecting Temporal Structure and Beat*, doi:10.1016/j.neuroimage.2020.116559.

## Quality control derivative

`derivatives/neuralreport/` contains the four sanitized outputs of the light metadata-and-timeline NeuralReport pass: `README.md`, `dataset_description.json`, `report.html`, and `summary.json`. The pass covered all 97 recordings, found no corrupt or all-NaN recordings, and reported 32.392144 hours. Its optional stimulus extractor was unavailable, so the report makes no signal-decoding claim.
