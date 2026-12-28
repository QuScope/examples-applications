# QuScope Example Applications

Notebooks and tutorials for [QuScope](https://github.com/QuScope/QuScope), an open-source Python framework for quantum algorithms in (transmission) electron microscopy. The electron wavefunction is amplitude-encoded on qubits, and every optical element (phase grating, Fresnel propagation, objective lens) is a diagonal unitary between quantum Fourier transforms. Results are validated against classical references such as abTEM. Version 0.4 adds electron energy-loss spectroscopy of small correlated models.

Website: https://quscope.github.io · Docs: https://quscope.readthedocs.io

## Pick your version

| folder | QuScope | status | contents |
|---|---|---|---|
| [`v0.4/`](v0.4) | 0.4.0 | **current** | momentum-resolved EELS of a Hubbard chain; CTEM, CTF, multislice and STEM examples |
| [`v0.3/`](v0.3) | 0.3.0 | released | frozen-phonon averages, MoSe2 and MoS2 CTEM, thermal CTEM, CBED and STEM of SrTiO3 vs abTEM, notebook template |
| [`v0.2/`](v0.2) | 0.2.0 and 0.2.1 | released | CTEM and STEM pipelines, CTF, Si3N4 multislice, SrTiO3 STEM imaging vs abTEM |
| [`v0.1/`](v0.1) | 0.1.x | archived | first tutorials, paper example and legacy notebooks |

Each folder has its own README with the notebook list, the QuScope version each notebook needs, and install instructions. v0.3 also holds the notebook template and checklist.

## Layout

```
examples-applications/
├── v0.4/    11 notebooks (01, 10, 11 EELS; 02-09 imaging)
├── v0.3/    5 notebooks, 00_template.ipynb
├── v0.2/    8 notebooks (01-10, 12, 13), figures/ (reference outputs)
├── v0.1/    notebooks, legacy/, datasets/
├── LICENSE.txt
└── README.md
```

**Developed by** [Sean D. Lam](https://arxiv.org/search/quant-ph?searchtype=author&query=Lam,+S+D) and [Roberto dos Reis](https://arxiv.org/search/quant-ph?searchtype=author&query=Reis,+R+d), Northwestern University.

**Papers**
- [*QuScope: An Open-Source Python Framework for Quantum-Circuit Simulation of Transmission Electron Microscopy*](https://arxiv.org/abs/2608.02782), arXiv:2608.02782 [quant-ph], Aug 2026
- [*Quantum Algorithm Framework for Phase-Contrast Transmission Electron Microscopy Image Simulation*](https://doi.org/10.1103/q66t-dmrf), APS Open Science (2026), doi:10.1103/q66t-dmrf ([arXiv:2602.13438](https://arxiv.org/abs/2602.13438))

Contributions are welcome; see the [contributor guide](https://quscope.readthedocs.io/en/latest/contributing.html). MIT license.
