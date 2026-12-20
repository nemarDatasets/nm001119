# High-density EMG, IMU, Kinetic, and Kinematic Open-Source Dataset

## What this dataset is

BIDS (raw) neurophysiology dataset: High-density EMG, IMU, kinetic, and kinematic open-source data for comprehensive locomotion activities. This deposit contains 10 participant(s); task(s): levelground, stairsramps. Source record: https://figshare.com/articles/dataset/22227337.
References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896).https://doi.org/10.21105/joss.01896

In preparation

## Citation and contact

Hristo Dimitrov, Anthony M. J. Bull, Dario Farina. "High-density EMG, IMU, kinetic, and kinematic open-source data for comprehensive locomotion activities". https://figshare.com/articles/dataset/22227337.

## Conversion

Converted to BIDS-compliant files (`DatasetType`: `raw`) using MNE-BIDS retaining the source signal values.

## Licence and ethics status (2026-12-04)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experimental evaluations were approved by the research ethics committee at Imperial College London (21IC6941) and were conducted according to the declaration of Helsinki. Written informed consent was provided to all participants prior to their participation.

## At a glance

- 10 participant(s); task(s): levelground, stairsramps (conversion is unmodified; details in Conversion above).

## Exact source version

Converted from Figshare article 22227337, version 2 (DOI 10.6084/m9.figshare.22227337.v2, https://doi.org/10.6084/m9.figshare.22227337.v2); the downloaded source files match version 2 (P01.zip is 252,108,693 bytes in version 2 and 252,030,427 bytes in version 1; the download also holds the version-2-only files EMG_Array_CAD_File.DXF and the MATLAB scripts).

## Release Scope Note
This NEMAR BIDS release contains only the converted EMG recordings and auxiliary channels across 10 subjects. Separate kinetic and kinematic data from the broader Figshare source were not converted into this BIDS release.


## Recording Setup
Surface EMG recordings were acquired at 2000.0 Hz.

## File Organization / BIDS Directory Layout
- : BIDS dataset metadata
- : Subject metadata
- : Per-subject EMG recordings (), sidecar metadata (), channel tables (), and event tables () across 20 recordings total.
