# High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset

## What this dataset is

This is a partial BIDS conversion of the Figshare record of the same title. It contains 20 high-density surface EMG recordings with tibial IMU channels, from 10 participants walking on level ground, stairs and ramps. The kinetic and kinematic data named in the title are **not** in this release.

- 10 participants (`sub-01` to `sub-10`), no session level, 2 recordings each, 1.7075 hours in total.
- `task-levelground`: level-ground walking, stand-to-walk, sit-to-stand-to-walk and sidestepping.
- `task-stairsramps`: stair and ramp ascent and descent.
- 70 channels per recording, all sampled at 2000 Hz.

| Channels | BIDS type | Units | Content |
|---|---|---|---|
| `EMG_ch1` to `EMG_ch64` | EMG | V | 64-channel electrode grid on the right lower leg |
| `IMU_ch1` to `IMU_ch6` | MISC | n/a | 6-axis IMU (3D acceleration and angular velocity) below the knee; units and axis order are not given here |

## What was not converted

The Figshare record also holds motion-capture marker positions, ground reaction forces, inverse kinematics and inverse dynamics, foot-event time stamps, segmented trials and example MATLAB scripts. None of these are in this repository. They are in the participant archives (`P01.zip` to `P10.zip`) at https://doi.org/10.6084/m9.figshare.22227337.v2.

## Source

- Dataset: Hristo Dimitrov, Anthony M. J. Bull, Dario Farina. "High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset". Figshare, version 2. URL: https://doi.org/10.6084/m9.figshare.22227337.v2 (DOI 10.6084/m9.figshare.22227337.v2).
- Article: "High-density EMG, IMU, kinetic, and kinematic open-source data for comprehensive locomotion activities", Scientific Data, 2023. https://doi.org/10.1038/s41597-023-02679-x

## Conversion

The source provides the raw EMG and IMU signals as MATLAB `SensorData` files, one for level ground and one for stairs and ramps per participant. They were written to BDF with MNE-BIDS 0.20.0, with EMG scaled by 286 nV per least significant bit, the factor given in the article. BDF stores whole one-second records, so each file is padded to the next full second; `RecordingDuration` in each `*_emg.json` gives the time of the last source sample, and a `BAD_ACQ_SKIP` annotation in each BDF is not repeated in `*_events.tsv`.

## Recording setup

EMG was acquired with a Sessantaquattro amplifier (OT Bioelettronica) and a custom 64-channel grid; the IMU was an ICM-20602 (TDK). The Figshare record describes the EMG as bipolar.

Five EMG channels hold a constant value for a whole recording, in the source files as well, and are marked `bad` in `*_channels.tsv`: `EMG_ch34` in `sub-04` `task-levelground`, and `EMG_ch61` to `EMG_ch64` in `sub-05` `task-stairsramps`.

## Events

The `*_events.tsv` files hold 3796 locomotion-state events. `trial_type` keeps the source label and `value` is its numeric code (listed in `events.json`). A label such as `LW/RA` marks a transition from the first state to the second. The article does not define the abbreviations; the readings below are inferred from the activities it describes.

| Label | Reading | Label | Reading |
|---|---|---|---|
| `LW` | level walking | `STA` | stair ascent |
| `SS` | sidestepping | `STD` | stair descent |
| `SIT` | sitting | `RA` | ramp ascent |
| `STAND` | standing | `RD` | ramp descent |

## Ethics

Quoted from the article: "The experimental evaluations were approved by the research ethics committee at Imperial College London (21IC6941) and were conducted according to the declaration of Helsinki. Each participant was briefed and provided with an information form to inform them of the procedure and potential risks before engaging in the experiment. Written informed consent was provided to all participants prior to their participation."

## Licence

CC-BY-4.0, matching the source record. The full text is in `LICENSE`.

## Privacy

All 20 BDF files were read in full (headers and every annotation). Patient and recording fields hold only `X` placeholders, the start date is the placeholder 01.01.85, and the annotations contain only the event labels above and `BAD_ACQ_SKIP`. The NEMAR identifier screen reported these files as incomplete because it reached its annotation read limit. `acq_time` is `n/a` in every `*_scans.tsv`. `participants.tsv` gives sex, age, weight, height and IMU placement distances.

## File layout

- `sub-XX/sub-XX_scans.tsv`
- `sub-XX/emg/`: `*_emg.bdf`, `*_emg.json`, `*_channels.tsv`, `*_events.tsv` and `*_events.json` for each task
- `participants.tsv`, `participants.json`, `events.json`, `dataset_description.json`, `CHANGES`, `LICENSE`
- `derivatives/neuralreport/`: automated quality-control report
