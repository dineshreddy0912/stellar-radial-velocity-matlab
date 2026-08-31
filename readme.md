# Stellar Spectrum Analysis and Radial Velocity Determination Using MATLAB

## 📌 Overview

This project analyzes stellar spectral data using MATLAB to identify the H-alpha absorption line and estimate the radial velocity of a star using the Doppler effect.

The project demonstrates how astronomical spectroscopy, numerical analysis, and MATLAB programming can be combined to determine the motion of a star relative to an observer.

---

## 🎯 Objectives

- Load and analyze stellar spectral data.
- Construct the wavelength axis using wavelength calibration parameters.
- Visualize the stellar spectrum.
- Identify the H-alpha absorption feature.
- Determine the observed H-alpha wavelength.
- Calculate the redshift.
- Estimate the radial velocity of the star.
- Visualize and interpret the results.

---

## 🔬 Scientific Background

Stars emit electromagnetic radiation containing spectral lines produced by atoms and molecules in their atmospheres.

When a star moves relative to an observer, its spectral lines are shifted because of the Doppler effect.

The redshift is calculated using:

z = (λ_observed / λ_rest) - 1

For H-alpha:

λ_rest = 656.28 nm

For relatively low radial velocities:

v = zc

where:

c = 299792.458 km/s

---

## 📊 Dataset

The project uses stellar spectral data stored in a MATLAB `.mat` file.

The spectrum contains intensity measurements corresponding to wavelength samples.

The wavelength calibration used in the analysis is:

- Starting wavelength: 630.02 nm
- Wavelength interval: 0.14 nm
- H-alpha rest wavelength: 656.28 nm

The wavelength vector is reconstructed using:

λ_n = λ_start + (n - 1)Δλ

---

## ⚙️ Methodology

```text
Stellar Spectral Data
        ↓
Load MATLAB Dataset
        ↓
Determine Number of Observations
        ↓
Wavelength Calibration
        ↓
Construct Wavelength Vector
        ↓
Select Stellar Spectrum
        ↓
Plot Spectrum
        ↓
Detect H-alpha Absorption Line
        ↓
Determine Observed Wavelength
        ↓
Calculate Redshift
        ↓
Calculate Radial Velocity
        ↓
Interpret Results
