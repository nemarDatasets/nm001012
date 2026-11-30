[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001012-blue)](https://doi.org/10.82901/nemar.nm001012)

# Real-time Synthesis of Imagined Speech Processes from Minimally Invasive Recordings of Neural Activity

## What this dataset is

Stereotactic EEG (sEEG) recorded from one epilepsy patient during overt, whispered and imagined speech and a follow-the-dot task, released by the authors with the paper named in the title (Angrick et al., Communications Biology 2021). Six continuous recordings: tasks `exec`, `imag`, `imagine`, `speech`, `whisper` and `followthedot` (labels as in the source file names).

## Source and license

- Source record: https://osf.io/cng9b/ (doi:10.17605/osf.io/cng9b)
- License on the source record: CC-BY 4.0 (as returned by the OSF API)
- Paper: https://doi.org/10.1038/s42003-021-02578-0

## Conversion for NEMAR

The source recordings were written to BrainVision without filtering, re-referencing or resampling. Channel types (SEEG, TRIG, ECG) follow the source channel labels.

## Known limitations

- Electrode coordinates are not part of the source release; `electrodes.tsv` is `n/a`.
- The recording reference is not stated in the source files (`iEEGReference` is `n/a`).
- No participant demographics are provided by the source.

## Ethics

> The experiment design was approved by the IRB of Maastricht University and Epilepsy Center Kempenhaeghe and was conducted in a clinical environment under the supervision of experienced healthcare staff.

Source of this statement: Angrick et al. 2021, doi:10.1038/s42003-021-02578-0 (Europe PMC PMC8460739), checked verbatim on 2026-11-28.

## How to cite

Cite the OSF record (doi:10.17605/osf.io/cng9b) and Angrick et al., Communications Biology 2021, doi:10.1038/s42003-021-02578-0.
