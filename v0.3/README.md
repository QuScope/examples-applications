# v0.3: examples for QuScope 0.3.0

QuScope 0.3.0 (December 2026) adds frozen-phonon averages with an error bar, the MoSe2 material and atomic potentials taken from abTEM.

| notebook | topic | written for QuScope |
|---|---|---|
| `01_frozen_phonon_average` | thermal average of an annular-detector signal for 40.8 A of gold with `estimate_mean`, checked against 600 plain frozen-phonon runs; lower bound on quantum circuit calls (about 1.5 min) | 0.3.0 |
| `02_mose2_ctem` | MoSe2 and MoS2 monolayers through the same phase-contrast circuit (12 qubits), checked against the classical FFT calculation | 0.3.0 |

In 01 the estimate and plain sampling differ by 0.84 combined standard errors, and the estimate costs 899 full-grid runs where plain sampling needs 2,176 for the same tolerance. In 02 the quantum and classical images agree to 5e-15, and the Se2 column carries 1.62 times the projected potential of the Mo column (0.94 for S2).

## Install

Python >= 3.11.

```bash
pip install "quscope[viz]==0.3.0"
```

## Planned examples

None of these is written. The status column says what QuScope 0.4.0 provides for each.

| example | what it shows | reference | status in QuScope 0.4.0 |
|---|---|---|---|
| CBED of SrTiO3 [001] | CBED pattern, thickness series | abTEM `PixelatedDetector` | `simulate_cbed` uses a Bloch-wave or single-slice exit wave; there is no multislice CBED circuit |
| frozen-phonon STEM of SrTiO3 | HAADF and ADF with thermal vibrations, convergence with the number of configurations | abTEM `FrozenPhonons` | `estimate_mean` covers plane-wave illumination only |
| CBED with TDS | diffuse background of the CBED pattern from frozen-phonon averaging | abTEM | needs both rows above |
| thermal vibrations in CTEM | frozen-phonon CTEM image | abTEM | `DetectorSignal.potentials` gives slice potentials of displaced atoms for `QuantumMultisliceCircuit` |

Notebook 13 in [`../v0.2`](../v0.2) has no thermal scattering, so its absolute HAADF and ADF levels are idealised; the second example above is its direct follow-up.

QuScope notebooks to start from, in `notebooks/` of the QuScope repo: `08_multislice_circuit` and `11_bloch_wave`.

Not planned:

* Nanobeam diffraction, Kikuchi and EBSD patterns. QuScope 0.4.0 removed them.
* SAED as a separate example.
* Image analysis (encoding, filters, denoising) and EELS analysis (QRLD, QKKT), which the old README listed as "coming soon".

EELS simulation starts in [v0.4](../v0.4).

## Writing a notebook

Copy [`00_template.ipynb`](00_template.ipynb). Checklist:

1. Name it `NN_topic.ipynb`, continuing the numbering, and state the minimum QuScope version in the first cell.
2. Validate against a classical reference (abTEM, py4DSTEM, or a closed form) with numbers and an `assert`, not only a picture.
3. Execute it top to bottom and commit the outputs; it must run without errors in a clean environment.
4. No local paths in outputs (`grep -l "/Users/" *.ipynb` should be empty); data files go in a `datasets/` folder next to it.
5. Say what is idealised (periodic cell, no thermal scattering, grid size) and what the run costs in qubits and time.
6. Keep the kernel spec as `python3`.
