# Headphones–Speakers: A multimodal dataset of human standstill and micromotion to music

**Note:** This release contains motion-capture data only.

Source repository: https://zenodo.org/records/22040643 (DOI: 10.5281/zenodo.22040643). Licence: CC-BY-4.0.
Associated publication: Zelechowska et al. (2020), Frontiers in Psychology, DOI: 10.3389/fpsyg.2020.00698.

This BIDS Motion dataset contains 200 Hz Qualisys whole-body optical motion capture recordings (22 reflective markers, 66 POS channels in m) from 42 participants (86 recordings, 11.9426 hours total) standing while listening to musical excerpts over headphones (`task-headphones`) and loudspeakers (`task-speakers`).

## Scope
All 42 upstream participants and all 86 Qualisys optical motion capture recordings (`mocap_data/*.tsv`) are included. Auxiliary breathing-belt TSVs, balance-board text logs, accelerometer TSVs, room audio files, questionnaire TSVs, and consent/questionnaire PDFs from the upstream deposit were omitted. Segment events from `metadata/segments.tsv` are attached to the 78 recordings that have upstream segment annotations; the 8 remaining recordings without upstream segment rows carry motion timeseries only.

## Label Key
- `task-headphones`: standing still while listening to silence and musical excerpts over headphones.
- `task-speakers`: standing still while listening to silence and musical excerpts over loudspeakers.
- `tracksys-omc`: Qualisys Oqus 200 Hz optical motion capture system.
- `run-01`, `run-02`: sequential recordings when upstream contains multiple takes for the same participant and playback condition.

## Ethics
The study obtained ethical approval from the Norwegian Centre for Research Data (NSD), under the project identification number 58546. The participants provided their written informed consent to participate in this study.

## Conversion Notes
- Converted all 200 Hz Qualisys marker exports (`mocap_data/*.tsv`) from mm to SI m into BIDS Motion (`sub-01`..`sub-42`).
- Attached playback segment timing from `metadata/segments.tsv` for the 78 recordings with verified segment alignment.
