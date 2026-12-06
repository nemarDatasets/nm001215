# Headphones–Speakers: A multimodal dataset of human standstill and micromotion to music

Source repository: https://zenodo.org/records/22040643 (DOI: 10.5281/zenodo.22040643).
Associated publication: Zelechowska et al. (2020), Frontiers in Psychology, DOI: 10.3389/fpsyg.2020.00698.

This BIDS Motion dataset contains 200 Hz Qualisys whole-body optical motion capture recordings (22 reflective markers, 66 POS channels in m) from 42 participants (86 recordings, 11.9426 hours total) standing while listening to musical excerpts over headphones (`task-headphones`) and loudspeakers (`task-speakers`).

## Ethics
The study obtained ethical approval from the Norwegian Centre for Research Data (NSD), under the project identification number 58546. The participants provided their written informed consent to participate in this study.

## Conversion Notes
- Converted all 200 Hz Qualisys marker exports (`mocap_data/*.tsv`) from mm to SI m into BIDS Motion (`sub-01`..`sub-42`).
- Attached playback segment timing from `metadata/segments.tsv` for the 78 recordings with verified segment alignment.
