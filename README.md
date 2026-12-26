[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001119-blue)](https://doi.org/10.82901/nemar.nm001119)

# High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset

## Locomotion subset with raw EMG and tibial IMU only

**The kinetic and kinematic data were not converted.** The title above and the `Name` field reproduce the full Figshare title. This BIDS release contains 20 recordings from 10 participants, with locomotion labels. Each BDF contains 64 EMG channels and 6 auxiliary IMU channels. There are no separate force, marker or joint data channels.

- 10 participants (`sub-01` to `sub-10`), no session level, 2 recordings each, 1.7075 hours including end padding (6,147 seconds).
- `task-levelground`: level-ground walking, stand-to-walk, sit-to-stand-to-walk and sidestepping.
- `task-stairsramps`: stair and ramp ascent and descent.
- 70 channels per recording, acquired and stored at 2000 Hz.

| Channels | BIDS type | Units | Content |
|---|---|---|---|
| `EMG_ch1` to `EMG_ch64` | EMG | V | 64-channel electrode grid on the right lower leg |
| `IMU_ch1` to `IMU_ch6` | MISC | n/a | 6-axis IMU (3D acceleration and angular velocity) below the knee in source channel order |

The BDF headers express EMG in microvolts (`uV`). The channel tables use volts (V), so multiply BDF physical EMG values by 10⁻⁶ to obtain volts. The IMU channels retain the numeric scale of the source table. The article and Figshare README do not specify the axis order or physical units for these numbered columns. The IMU unit fields are blank in BDF and `n/a` in the channel tables. Do not apply the EMG conversion factor to IMU values.

## Where to find the omitted data

Open the [Figshare version 2 files](https://doi.org/10.6084/m9.figshare.22227337.v2) and select the participant archives (`P01.zip` through `P10.zip`). They contain motion-capture marker trajectories (`.trc`), ground reaction forces (`.mot`), inverse kinematics and inverse dynamics results, segmented trials and foot-event times. Those data remain upstream. The four MATLAB scripts, source README and electrode layout drawing are separate files on Figshare and are also omitted.

## Source

- Dataset: Hristo Dimitrov, Anthony M. J. Bull, Dario Farina. "High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset". Figshare, version 2. URL: https://doi.org/10.6084/m9.figshare.22227337.v2 (DOI 10.6084/m9.figshare.22227337.v2).
- Article: "High-density EMG, IMU, kinetic, and kinematic open-source data for comprehensive locomotion activities", Scientific Data, 2023. https://doi.org/10.1038/s41597-023-02679-x

## Conversion

The conversion used 20 raw MATLAB sensor tables, two per participant. The 10 level-ground files end in `_LG_SensorData.mat`. The stairs and ramps files end in `_SR_SensorData.mat` (8 files) or `SensorDataSR.mat` (2 files). They were written to BDF with MNE-BIDS 0.20.0, with EMG scaled by 286 nV per least significant bit, the factor given in the article. These BDF files use one-second records with padding to the next full second. `RecordingDuration` in each `*_emg.json` gives the time of the last source sample, and a `BAD_ACQ_SKIP` annotation in each BDF is not repeated in `*_events.tsv`.

## Recording setup

EMG was acquired with a Sessantaquattro amplifier (OT Bioelettronica) and a custom 64-channel grid. The IMU was an ICM-20602 (TDK). The Figshare record describes the EMG as bipolar.

Five EMG channels hold a constant value for a whole recording. The `*_channels.tsv` tables mark these channels as `bad` for `EMG_ch34` in `sub-04` `task-levelground`, and `EMG_ch61` to `EMG_ch64` in `sub-05` `task-stairsramps`.

## Events

The `*_events.tsv` files hold 3,796 locomotion-state events. These describe activity states, not heel strikes or toe-offs. `trial_type` keeps the source label. The conversion assigns one of 20 numeric codes in `value` (listed in `events.json`). A label such as `LW/RA` marks a transition from the first state to the second. The article does not define the abbreviations. The readings below are inferred from the activities it describes.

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

The 20 BDF files use placeholder patient and recording identifiers and the placeholder start date 01.01.85. Their 3,816 annotations comprise 3,796 locomotion labels and 20 padding markers (`BAD_ACQ_SKIP`). The NEMAR identifier screen reported these files as incomplete because it reached its annotation read limit. `acq_time` is `n/a` in every `*_scans.tsv`. `participants.tsv` gives sex, age, weight, height and IMU placement distances.

## File layout

- `sub-XX/sub-XX_scans.tsv`
- `sub-XX/emg/`: `*_emg.bdf`, `*_emg.json`, `*_channels.tsv`, `*_events.tsv` and `*_events.json` for each task
- `participants.tsv`, `participants.json`, `events.json`, `dataset_description.json`, `CHANGES`, `LICENSE`
- `derivatives/neuralreport/`: automated quality-control report
