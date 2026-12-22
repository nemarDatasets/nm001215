[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001215-blue)](https://doi.org/10.82901/nemar.nm001215)

# Headphones–Speakers: A multimodal dataset of human standstill and micromotion to music

**Note:** This release contains motion-capture data only. It contains no audio, no accelerometer, no breathing-belt, no balance-board and no questionnaire data.

Source repository: https://zenodo.org/records/22040643 (DOI: 10.5281/zenodo.22040643, version 2.1.4). Licence: CC-BY-4.0.
Associated publication: Zelechowska et al. (2020), Frontiers in Psychology, DOI: 10.3389/fpsyg.2020.00698.

This BIDS Motion dataset contains 200 Hz Qualisys whole-body optical motion capture recordings (22 reflective markers, 66 POS channels in m) from 42 participants (86 recordings, 11.9426 hours total) standing while listening to musical excerpts over headphones (`task-headphones`) and loudspeakers (`task-speakers`).

**Key counts:** 42 participants · 86 recordings · 66 channels per recording · 200 Hz sampling rate · 11.9426 hours of recording.

## Authorship: why the companion paper has four authors and this dataset has three

The companion publication (Frontiers in Psychology, 2020) has four authors: Zelechowska, Gonzalez-Sanchez, Laeng and Jensenius. The dataset record on Zenodo (DOI 10.5281/zenodo.22040643) and this dataset's `Authors` field list the three dataset creators: Zelechowska, Gonzalez-Sanchez and Jensenius. Bruno Laeng is a co-author of the paper but is not a creator of the Zenodo dataset record.

## Directory layout

```
README.md
CHANGES
LICENSE                              # CC-BY-4.0 legal code (official SPDX text)
dataset_description.json
participants.tsv                     # 42 rows, one per participant
participants.json
events.json                          # column descriptions for *_events.tsv
sub-01/ … sub-42/
  motion/
    sub-XX_task-headphones_tracksys-omc_motion.tsv     # 200 Hz POS samples, 66 channels, m
    sub-XX_task-headphones_tracksys-omc_motion.json    # sidecar: sampling rate, channel counts, duration
    sub-XX_task-headphones_tracksys-omc_channels.tsv   # one row per channel
    sub-XX_task-headphones_tracksys-omc_events.tsv     # segment events (where upstream has them)
    sub-XX_task-speakers_tracksys-omc_motion.tsv
    sub-XX_task-speakers_tracksys-omc_motion.json
    sub-XX_task-speakers_tracksys-omc_channels.tsv
    sub-XX_task-speakers_tracksys-omc_events.tsv
    # Where upstream has a second take of the same condition, files carry run-01 / run-02 instead of no run label
    # (e.g. sub-05 headphones). Only the run-NN files that exist on disk are included.
    sub-XX_task-<task>_tracksys-omc_run-NN_motion.tsv / _motion.json / _channels.tsv / _events.tsv
```

There are 86 `*_motion.tsv` files (one per recording), 86 `*_motion.json` and 86 `*_channels.tsv` files. There are 78 `*_events.tsv` files, one for each recording that has upstream segment annotations; the other 8 recordings carry motion timeseries only. No `*_scans.tsv` files are included.

## Scope
All 42 upstream participants and all 86 Qualisys optical motion capture recordings in the upstream Zenodo archive (the `mocap_data/*.tsv` files inside record 22040643, not a path in this repository) are included. The upstream archive also contains auxiliary breathing-belt TSVs, balance-board text logs, accelerometer TSVs, room audio files, questionnaire TSVs and consent/questionnaire PDFs. These were omitted from this release. Segment events from the upstream archive's `metadata/segments.tsv` file are attached to the 78 recordings that have upstream segment annotations; the 8 remaining recordings without upstream segment rows carry motion timeseries only.

## Label Key
- `task-headphones`: standing still while listening to silence and musical excerpts over headphones.
- `task-speakers`: standing still while listening to silence and musical excerpts over loudspeakers.
- `tracksys-omc`: Qualisys Oqus 200 Hz optical motion capture system.
- `run-01`, `run-02`: sequential recordings when upstream contains multiple takes for the same participant and playback condition.

## Ethics
The study obtained ethical approval from the Norwegian Centre for Research Data (NSD), under the project identification number 58546. The participants provided their written informed consent to participate in this study.

## Conversion Notes
- Converted all 200 Hz Qualisys marker exports (the `mocap_data/*.tsv` files in the upstream Zenodo archive) from mm to SI m into BIDS Motion (`sub-01`..`sub-42`).
- Attached playback segment timing from the upstream archive's `metadata/segments.tsv` for the 78 recordings with verified segment alignment.
