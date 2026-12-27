# v0.4: examples for QuScope 0.4.0

QuScope 0.4.0 (December 2026) adds electron energy-loss spectroscopy (`quscope.eels`).

| notebook | topic | written for QuScope |
|---|---|---|
| `01_momentum_resolved_eels` | loss map of a four-site Hubbard chain from local-kick circuits (8 qubits, 80 circuits, a few seconds on the Aer simulator), checked against exact diagonalization | 0.4.0 |

The notebook compares the sampled map with three noiseless controls. The circuits agree with a noiseless run of the same protocol to within 1.5 standard errors. The product formula changes the integrated loss by at most 3.4% of its peak value and the dimer-product preparation by at most 1.9%.

## Install

Python >= 3.11.

```bash
pip install "quscope[viz]==0.4.0"
```

## Paper

The circuit framework that QuScope builds on is published in:

S. D. Lam and R. dos Reis, [*Quantum Algorithm Framework for Phase-Contrast Transmission Electron Microscopy Image Simulation*](https://doi.org/10.1103/q66t-dmrf), APS Open Science (2026), doi:10.1103/q66t-dmrf ([arXiv:2602.13438](https://arxiv.org/abs/2602.13438)).

It covers phase-contrast imaging. The EELS module in this folder is not described there.

## More EELS examples

The QuScope repository has scripts for the tools in `quscope.eels.experimental`, whose names and signatures may change between releases: `examples/eels_ladder.py`, `eels_ramsey.py`, `eels_scan_replay.py`, `eels_directional.py`, `eels_kagome.py` and `eels_hall_surface.py`. Its `docs/eels.md` describes each one.

## Notes

* The notebook uses only the stable `quscope.eels` interface and needs no reference package.
* The response is relative: it has no Coulomb weighting, elastic background or detector calibration.
* The seed is fixed, so a re-run reproduces the stored numbers.
