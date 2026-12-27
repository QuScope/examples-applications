# v0.4: development examples

QuScope 0.4 adds electron energy-loss spectroscopy (`quscope.eels`). It is a development version (0.4.0.dev0) and is not on PyPI.

| notebook | topic | written for QuScope |
|---|---|---|
| `01_momentum_resolved_eels` | loss map of a four-site Hubbard chain from local-kick circuits (8 qubits, 80 circuits, a few seconds on the Aer simulator), checked against exact diagonalization | 0.4.0.dev0 |

The notebook compares the sampled map with three noiseless controls. The circuits agree with a noiseless run of the same protocol to within 1.5 standard errors. The product formula changes the integrated loss by at most 3.4% of its peak value and the dimer-product preparation by at most 1.9%.

## Install

Python >= 3.11.

```bash
pip install "quscope[viz] @ git+https://github.com/QuScope/QuScope.git@dev-eels" notebook
```

`dev-eels` is the development branch ([QuScope PR #38](https://github.com/QuScope/QuScope/pull/38)). Once it is merged, drop `@dev-eels`.

## More EELS examples

The QuScope repository has scripts for the tools in `quscope.eels.experimental`, whose names and signatures may change between releases: `examples/eels_ladder.py`, `eels_ramsey.py`, `eels_scan_replay.py`, `eels_directional.py`, `eels_kagome.py` and `eels_hall_surface.py`. Its `docs/eels.md` describes each one.

## Notes

* The notebook uses only the stable `quscope.eels` interface and needs no reference package.
* The response is relative: it has no Coulomb weighting, elastic background or detector calibration.
* The seed is fixed, so a re-run reproduces the stored numbers.
