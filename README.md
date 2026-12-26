# STEW: Simultaneous Task EEG Workload Dataset

This EEG derivative contains 96 BrainVision recordings from all 48 participants in the MONSTER release of STEW. Each participant contributes two 150-second recordings, for a total of four hours.

## Source

The conversion uses https://huggingface.co/datasets/monster-monash/STEW at revision `923edf62979de38b907b2c2ad684e3b734126bee`. The [MONSTER benchmark](https://arxiv.org/abs/2502.15122) distributes overlapping windows of the original [IEEE DataPort dataset](https://doi.org/10.21227/44r8-ya50) by Wei Lun Lim, Olga Sourina and Lipo Wang. The [STEW article](https://doi.org/10.1109/TNSRE.2018.2872924) describes the study.

We used all 28,512 windows in `STEW_X.npy`, their targets in `STEW_y.npy` and the participant grouping in `STEW_subject_id.csv`. The source arrays, CSV files, loader, metadata and cross-validation splits are omitted. The conversion uses the mirror rather than the original DataPort exports. It includes neither questionnaire scores nor the other tasks described in the broader experiment.

## Acquisition and reconstruction

The Emotiv EPOC recorded 14 EEG channels at 128 Hz. The derivative retains that sampling rate. Each recording joins 297 two-second windows in source order. Adjacent windows share 192 identical samples per channel. Retaining each overlap once gives 19,200 samples per channel. The conversion preserves the mirror's floating-point values without filtering, re-referencing or resampling.

Channel names follow the column order in the DataPort documentation. The mirror leaves the reference and physical units unspecified. The BrainVision headers use a nominal microvolt scale with resolution 1 to store the numeric values. The channel tables mark physical units as unavailable. Absolute voltage measurements require independent calibration.

## Tasks and events

The experiment included eyes-open rest and the SIMKAP multitasking test. Both use `task-workload` because the mirror does not identify the condition for each recording. For each participant, `run-01` and `run-02` follow the order of the two blocks in the mirror. They do not establish acquisition order.

Each event spans a recording. The labels `class_0` and `class_1` preserve the two numeric targets. The mirror describes a workload rating threshold of 4 on a nine-point scale. Its documentation does not explicitly map each number to a rating category. The thesis also reports missing ratings for three participants in the questionnaire analysis. Interpret the codes as benchmark targets only.

## Research ethics and written consent

Wei Lun Lim's [doctoral thesis](https://hdl.handle.net/10356/137111), section 3.2.1.2, page 47, describes consent for the SIMKAP experiment:

> Participants were informed of the experimental procedure and written consent was obtained.

The thesis supervisor also affirms compliance with Nanyang Technological University’s ethics policies in the Supervisor Declaration Statement (p. II). Section 3.2.2 explains that two incomplete records were excluded from the 50 participants recruited. Section 3.2.1.3 links the questionnaire to chapter 5, which the author identifies as the STEW study. Section 6.2.1 identifies the 48-participant rest and multitasking dataset as STEW.

## Quality control and license

The signal quality report is in [derivatives/neuralreport/report.html](derivatives/neuralreport/report.html). The mirror and IEEE DataPort both specify [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE).
