# AMSAT Data Analysis

**Space Detector Lab
Analysis of AMSAT experimental data using Python and Jupyter Notebook.

## Overview

Analysis of AMSAT experimental data using Python and Jupyter Notebook. This repository contains the completed analysis of four experiments investigating satellite rotation, angular acceleration, solar panel performance and ground station communication delays, alongside additional experimental investigations and the final individual assignment report.

## Exercises

### Exercise 1: Rotation Rate
Determination of satellite rotation rate using Fourier and Lomb-Scargle analysis of solar panel voltages, including sampling limitations and aliasing correction.

### Exercise 2: Angular Acceleration
Comparison of accelerometer, gyroscope and solar panel measurements, including sensor calibration, measurement accuracy and turntable tolerance.

### Exercise 3: Solar Panel Degradation
Investigation of the effect of partial solar panel coverage on output voltage and current.

### Exercise 4: Ground Station Delay
Analysis of communication delays, onboard processing time and the effect of simultaneous tasks on system performance.

## Additional Analysis

Further experimental investigations include:

- Atmospheric pressure measurements
- Comparison with meteorological records
- Altitude estimation
- Effect of lamp distance on solar panel output
- Manual changes in rotation speed

## Repository Contents

| File / Folder | Description |
| --- | --- |
| `AMSAT-Analysis.ipynb` | Complete analysis of the four assignment exercises |
| `AMSAT-Extra-Analysis.ipynb` | Additional experimental investigations |
| `H.OLearyJeffers_PHYC40870_AMSATS.pdf` | Final individual assignment report, including results, discussion and references |
| `figures/` | Generated figures organised by exercise |
| `Workshop Amsats/Amsats/Measurements/` | Experimental measurement files |
| `Workshop Amsats/Amsats/logfile.log` | Experimental communication and execution logs |
| `README.md` | Repository overview |

## Dependencies

- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- SciPy
- Astropy

## Running the Analysis

Open the Jupyter notebooks from the root directory of the repository and run all cells in order.

Measurement files are loaded using relative paths, and generated figures are saved to their corresponding exercise folders.

## Assignment

The experimental work and data analysis were conducted collaboratively as part of the Space Detector Lab.
