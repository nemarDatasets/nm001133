[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001133-blue)](https://doi.org/10.82901/nemar.nm001133)

# Large Language Models Show Signs of Alignment with Human Neurocognition During Abstract Reasoning

## What this dataset is

BIDS (raw) EEG dataset: Large Language Models Show Signs of Alignment with Human Neurocognition During Abstract Reasoning. This deposit contains 25 participant(s); 5 session label(s); 108 EEG recording(s); task(s): abspattcomp. Source record: https://uvaauas.figshare.com/articles/dataset/Raw_Data/29573534/5.
Human Neurocognition During Abstract Reasoning: EEG and Eye-Tracking DatasetStudy OverviewThis dataset contains electroencephalography (EEG) recording, eye-tracking recording, and behavioral data from human participants performing an abstract reasoning task (visual analogy problem-solving). The original study investigated the alignment between Large Language Models (LLMs) and the human neural responses during abstract pattern completion and reasoning.Primary Research QuestionTo what extent do LLM representations reflect the neural mechanisms underlying human abstract reasoning?Reference Publications Main preprint: Pinier, C., Vargas, S. A., Steeghs-Turchina, M., Matzke, D., Stevenson, C. E., & Nunez, M. D. (2025). Large Language Models Show Signs of Alignment with Human Neurocognition During Abstract Reasoning. arXiv preprint arXiv:2508.10057 . Conference publications: Pinier, C., Vargas, S. A., Steeghs-Turchina, M., Matzke, D., Stevenson, C. E., & Nunez, M. (2026, March 6). Large language models show signs of alignment with human neurocognition during abstract reasoning [Poster session]. ICLR 2026 Workshop - From Human Cognition to AI Reasoning: Models, Methods, and Applications .

This BIDS dataset contains 108 recordings (108 BDF) from 25 subject labels, 39.6 h of data in total (measured from the file headers).


## Citation and contact

C.O.M. Pinier, Michael Nunez. "Large Language Models Show Signs of Alignment with Human Neurocognition During Abstract Reasoning". https://uvaauas.figshare.com/articles/dataset/Raw_Data/29573534/5. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Large Language Models Show Signs of Alignment with Human Neurocognition During Abstract Reasoning, https://doi.org/10.21942/uva.29573534.v5 (CC-BY-4.0), retrieved 2026-12-05.

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 2048.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: Ethics Review Board (FMG-UvA), University of Amsterdam, The Netherlands, approved 19-06-2024.

## At a glance

- 25 participant(s); 5 session(s); 108 EEG recording(s); task(s): abspattcomp; device (sidecar): Biosemi; sampling 2048.0 Hz (conversion is signal-identical; details in Conversion above).
