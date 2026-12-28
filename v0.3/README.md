# v0.3: examples for QuScope 0.3.0

QuScope 0.3.0 (December 2026) adds frozen-phonon averages with an error bar, the MoSe2 material and atomic potentials taken from abTEM.

| notebook | topic | written for QuScope |
|---|---|---|
| `01_frozen_phonon_average` | thermal average of an annular-detector signal for 40.8 A of gold with `estimate_mean`, checked against 600 plain frozen-phonon runs; lower bound on quantum circuit calls (about 1.5 min) | 0.3.0 |
| `02_mose2_ctem` | MoSe2 and MoS2 monolayers through the same phase-contrast circuit (12 qubits), checked against the classical FFT calculation | 0.3.0 |
| `03_thermal_ctem` | frozen-phonon CTEM image of SrTiO3 [001], 39 A thick, from the multislice circuit (14 qubits), vs abTEM image by image and against an independent abTEM ensemble | 0.3.0 |
| `04_srtio3_cbed` | CBED of SrTiO3 [001] (16 qubits): thickness series, thermal diffuse background, sampling with a finite number of electrons, vs abTEM | 0.3.0 |
| `05_frozen_phonon_stem` | HAADF, ADF, ABF and BF of SrTiO3 [001] with thermal vibrations, column by column (14 qubits), vs abTEM | 0.3.0 |

In 01 the estimate and plain sampling differ by 0.84 combined standard errors, and the estimate costs 899 full-grid runs where plain sampling needs 2,176 for the same tolerance. In 02 the quantum and classical images agree to 5e-15, and the Se2 column carries 1.62 times the projected potential of the Mo column (0.94 for S2).

In 03 every displaced configuration correlates with abTEM at 0.99999 or better, and the vibrations lower the image contrast from 0.577 to 0.493 of the incident intensity. In 04 the static patterns agree with abTEM up to 60 mrad at three thicknesses (correlation 1.00000, summed absolute difference at most 0.7%), and the thermal average agrees to 0.99995 and 1.1%. At 47 A, 7% of the beam is scattered diffusely below 60 mrad. In 05 the vibrations change the HAADF signal by -19% on Sr and +64% on Ti+O. The averages agree with abTEM to 0.6% (BF, ABF), 1.9% (ADF) and 6.8% (HAADF), the last limited by the 128-pixel grid.

## Comparing with abTEM

Three things decide whether QuScope and abTEM agree. The new notebooks handle all of them.

* **Lens sign.** QuScope's CTEM lens circuit applies exp(+iχ) (0.2.0 to 0.4.0), while its propagator and its STEM probe use the exp(-iχ) convention, as abTEM does. CTEM images therefore come out with inverted contrast. Until this changes in QuScope, pass both `defocus` and `cs` with the opposite sign, as 03 does. Notebook 02 has the uncorrected sign; its checks compare QuScope with its own classical twin and do not depend on it.
* **Displaced atoms.** abTEM interpolates atoms between pixels linearly, which weakens large scattering angles. `quscope.frozen_phonon.DetectorSignal` places them exactly. abTEM needs a finer grid to reach the same values: on a 128-pixel grid its HAADF signal on displaced columns is 12 to 30% below its own value at 512 pixels, where it agrees with QuScope on the same grid to within 2%.
* **Grid.** abTEM removes scattering beyond two thirds of the largest angle on the grid and the circuits do not. The pixel size has to be small enough that this scattering is negligible.

## Install

Python >= 3.11.

```bash
pip install "quscope[viz]==0.3.0"
```

## Planned examples

| example | what it shows | reference |
|---|---|---|
| STEM of a thicker crystal with thermal vibrations | HAADF against thickness | abTEM |
| correlated vibrations | detector signal with `harmonic_covariance` instead of independent atoms | plain sampling |

Not planned:

* Nanobeam diffraction, Kikuchi and EBSD patterns. QuScope 0.4.0 removed them, so examples would stop working after 0.3.0.
* SAED as a separate example.
* Image analysis (encoding, filters, denoising) and EELS analysis (QRLD, QKKT), which the old README listed as "coming soon".

EELS simulation starts in [v0.4](../v0.4).

## Writing a notebook

Copy [`00_template.ipynb`](00_template.ipynb). Checklist:

1. Name it `NN_topic.ipynb`, continuing the numbering, and state the minimum QuScope version in the first cell.
2. Validate against a classical reference (abTEM, py4DSTEM, or a closed form) with numbers and an `assert`, not only a picture.
3. Execute it top to bottom and commit the outputs; it must run without errors in a clean environment.
4. No local paths in outputs (`grep -lE "/Users/|Users\\\\" *.ipynb` should be empty); data files go in a `datasets/` folder next to it.
5. Say what is idealised (periodic cell, no thermal scattering, grid size) and what the run costs in qubits and time.
6. Keep the kernel spec as `python3`.
