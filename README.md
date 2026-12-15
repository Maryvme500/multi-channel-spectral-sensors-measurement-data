# Multi-channel Spectral Sensors Measurement Data

## Overview

This repository contains the experimental dataset associated with the manuscript:

**Health-Relevant Light Monitoring with Compact Multi-Channel Spectral Sensors: From Theoretical Limits to Practical Performance**

Yanwei Jin, Juan Yu, Linghan Zhang, Yunyi Zeng, and Borong Lin

The dataset supports the evaluation of compact multi-channel spectral sensors for health-relevant light monitoring, with a focus on spectral power distribution (SPD) reconstruction and the estimation of five α-opic efficacies of luminous radiation (ELRs).

The experimental measurements cover 33 lighting scenes and three spectral sensor configurations with 3, 8, and 14 visible-light channels.

## Dataset Contents

The dataset consists of three CSV files.

| File | Description |
|------|-------------|
| `measurement_scenes.csv` | Lighting scene metadata and reference photometric and colorimetric measurements. |
| `sensor_channel_readings.csv` | Calibrated channel readings from the 3-, 8-, and 14-channel sensor configurations. |
| `reference_spectra_CL-500A.csv` | Reference spectral power distributions measured using a Konica Minolta CL-500A illuminance spectrophotometer. |

All three files share a common identifier (`scene_id`), allowing measurements from the same lighting scene to be matched across files.

## Experimental Conditions

The dataset includes 33 lighting scenes covering the following light source types:

| Light source type | Number of scenes |
|-------------------|-----------------:|
| Conventional white LED | 12 |
| RGB LED | 10 |
| Daylight | 6 |
| Fluorescent light | 4 |
| Incandescent light | 1 |
| **Total** | **33** |

Conventional white LED and RGB LED scenes were grouped into the LED category for the pooled light-source analysis in the manuscript.

## Measurement Instruments

| Instrument | Configuration | Application |
|------------|---------------|-------------|
| ams OSRAM AS7343 | 3 channels | Broadband visible-light sensing |
| ams OSRAM AS7343 | 8 channels | Narrowband visible-light sensing |
| ams OSRAM AS7265X | 14 channels | Multi-channel visible-light sensing |
| Konica Minolta CL-500A | Reference instrument | Spectral, photometric, and colorimetric measurements |

The sensor prototypes and the reference instrument were positioned adjacent to one another, and measurements were conducted simultaneously under the same lighting conditions.

## Data Structure

### 1. measurement_scenes.csv

This file contains the lighting conditions and reference measurement parameters for each scene, including:

- Scene identifier
- Light source type
- Photopic illuminance (lx)
- Chromaticity coordinates
- Correlated color temperature (K)
- Peak wavelength (nm)
- Tristimulus values
- Color rendering indices
- Additional photometric and colorimetric parameters

Missing values indicate parameters that were unavailable or not reported by the reference instrument for the corresponding lighting conditions.

### 2. sensor_channel_readings.csv

This file contains 25 calibrated sensor channel readings for each lighting scene.

| Column prefix | Sensor configuration | Number of channels |
|---------------|----------------------|-------------------:|
| `3-ch_` | AS7343 broadband channels | 3 |
| `8-ch_` | AS7343 narrowband channels | 8 |
| `14-ch_` | AS7265X visible-light channels | 14 |

**Important:** The channel readings provided in this file have already been calibrated using the channel-specific correction coefficients described in the Supplementary Material of the manuscript. These coefficients should not be applied again.

The shared channel readings are rounded to one decimal place. Minor numerical differences may therefore occur when reproducing the results reported in the manuscript, which were calculated using the original numerical precision.

### 3. reference_spectra_CL-500A.csv

This file contains the reference spectral measurements for all 33 lighting scenes.

- Wavelength range: 380–780 nm
- Wavelength interval: 1 nm
- Number of wavelength samples per scene: 401
- Column naming convention: `380_nm`, `381_nm`, ..., `780_nm`

Each row represents the reference spectrum of one lighting scene.

## Data Usage

The dataset can be used to investigate:

- Spectral reconstruction using compact multi-channel sensors
- Spectral reconstruction accuracy under different light sources
- Estimation of photoreceptor-specific lighting metrics
- Relationships between spectral similarity and α-opic estimation accuracy
- Sensor selection for health-relevant light monitoring in buildings

In the associated study, relative SPDs were reconstructed using linear interpolation and normalized to their respective maximum values. Spectral reconstruction performance was evaluated using root mean square error (RMSE) and cosine similarity (CosSim).

The estimation accuracy of the five α-opic ELRs was evaluated using reference spectral measurements and the spectral sensitivity functions defined in CIE S 026/E:2018.

Detailed calculation procedures and evaluation methods are provided in the associated manuscript and its Supplementary Material.

## Data Scope

This repository contains the experimental measurement data collected in the associated study.

The 3,236 reference spectra used for theoretical sensor response modeling were obtained from previously published spectral databases. Their original sources are cited in Section 2.1 of the manuscript.

## Citation

If you use this dataset in your research, please cite the associated manuscript:

Jin, Y., Yu, J., Zhang, L., Zeng, Y., & Lin, B. 
Health-Relevant Light Monitoring with Compact Multi-Channel Spectral Sensors: From Theoretical Limits to Practical Performance.

Publication details and the article DOI will be added upon publication.

## Contact

For questions regarding the dataset or the associated research, please contact:

**Yunyi Zeng**  
School of Architecture and Urban Planning  
Chongqing University, China  
Email: y.zeng@cqu.edu.cn
