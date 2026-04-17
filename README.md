# Noise-Geometry Optimization Layer — Public Reproducible Demo

**GHZ-9 Structural Robustness Benchmark**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19360820.svg)](https://doi.org/10.5281/zenodo.19360820)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-green.svg)](https://www.python.org/)

## What this is

A reproducible benchmark demonstrating that the **coherence geometry** of quantum states — specifically, how coherence is distributed across Hamming distances — predicts observable robustness differences on real quantum hardware.

This is the public evidence base for the [Noise-Geometry Optimization Layer](docs/OnePager_v1.1_EN.pdf) proposal.

## Key result

| Platform | GHZ fidelity | Product fidelity | Advantage | p-value |
|----------|-------------|-----------------|-----------|---------|
| IBM Heron (9q) | 52.05% | 0.30% | ~173× | < 10⁻²⁶ |
| IonQ Forte (9q) | 83.00% | 32.88% | +50.12% | 7.17×10⁻²⁷ |

**Selectivity:** GHZ wins. W loses (adverse alignment with amplitude damping). Cluster ties (circuit overhead cancels structural benefit). The geometry predicts who wins.

## Benchmark question

> Can the structural geometry of coherence predict robustness differences between state families under backend noise — beyond what gate count and circuit depth explain?

## Repository structure

```
noise-geometry-demo/
├── README.md                          ← You are here
├── LICENSE                            ← MIT
├── requirements.txt                   ← Dependencies
├── ghz9_structural_robustness_demo.ipynb   ← Main notebook (flagship)
├── results/
│   ├── ibm_heron_9q_results.json      ← Pre-loaded IBM data
│   ├── ionq_forte_9q_results.json     ← Pre-loaded IonQ data
│   └── summary_table.csv             ← Combined results
├── figures/
│   ├── observable_by_family.png       ← Plot 1
│   ├── variance_by_family.png         ← Plot 2
│   └── shot_budget_comparison.png     ← Plot 3
└── docs/
    ├── OnePager_v1.1_EN.pdf           ← Executive summary
    └── Noise-Geometry-Optimization-Layer_WhitePaper_v1.1.pdf            ← Technical white paper
```

## Quick start

### Simulation mode (no hardware access needed)

```bash
git clone https://github.com/arturocerezo/noise-geometry-demo.git
cd noise-geometry-demo
pip install -r requirements.txt
jupyter notebook ghz9_structural_robustness_demo.ipynb
```

Set `MODE = "simulation"` in cell 2. The notebook runs the full protocol on Qiskit Aer with a realistic noise model.

### Hardware mode (requires IBM Quantum / IonQ credentials)

Set `MODE = "hardware"` and configure your API token in cell 2. Estimated cost: ~$50–100 USD depending on backend and shots.

### Pre-loaded results (no execution needed)

Set `MODE = "preloaded"` to skip execution entirely and analyze the published experimental data in `results/`.

## Notebook structure (14 sections)

| # | Section | Type | Purpose |
|---|---------|------|---------|
| 1 | Introduction | Markdown | What, why, one-paragraph abstract |
| 2 | Environment & setup | Code | Dependencies, mode selection, credentials |
| 3 | Benchmark hypothesis | Markdown | The question being tested |
| 4 | State families | Markdown + Code | What we compare and why |
| 5 | Circuit construction | Code | Build GHZ(n), product(n), display circuits |
| 6 | Observable definition | Markdown + Code | What we measure, how, why |
| 7 | Execution settings | Code | Shots, reps, backend config, transpilation |
| 8 | Run on simulator | Code | Aer with noise model |
| 9 | Run on hardware | Code | Real backend execution + save to disk |
| 10 | Results & plots | Code | 3 main visualizations |
| 11 | Shot-budget analysis | Code | Relative cost to reach target precision |
| 12 | Interpretation | Markdown | What this shows |
| 13 | Limitations | Markdown | What this does NOT show |
| 14 | Connection to the Noise-Geometry Optimization Layer | Markdown | Why the benchmark matters for the product |

## Dependencies

- Python ≥ 3.10
- qiskit ≥ 1.0
- qiskit-aer ≥ 0.14
- qiskit-ibm-runtime ≥ 0.20 (hardware mode only)
- numpy
- matplotlib
- scipy
- pandas

See `requirements.txt` for pinned versions.

## Experimental details

- **Qubits:** 9
- **Shots per circuit:** 4,000
- **Repetitions:** 20–25 per state family per backend
- **Observable:** P(00…0) + P(11…1) for GHZ; uniformity metric for product
- **Backends tested:** IBM Heron (r1/r2/r3), IonQ Forte 1, Rigetti Ankaa-3, IQM Garnet, IQM Emerald
- **Total experimental investment:** ~$3,800 USD
- **Experiment dates:** January 15–19, 2026

## What this does NOT prove

- Not universal improvement for all algorithms
- Not a replacement for error mitigation
- Not proof of general quantum advantage
- Not yet a full compiler product

The purpose is narrower: **structural coherence geometry provides predictive signal about robustness under backend noise, and that signal is experimentally reproducible across platforms.**

## Citation

If you use this benchmark or build on it, please cite:

```bibtex
@misc{cerezo2026ghz,
  author = {Cerezo, Arturo},
  title = {Structural Protection of GHZ States: Cross-Platform Validation},
  year = {2026},
  doi = {10.5281/zenodo.19360820},
  publisher = {Zenodo}
}
```

## Contact

**Arturo** — Quantum Benchmark Insights
- ORCID: [0009-0007-4739-4990](https://orcid.org/0009-0007-4739-4990)
- DOI: [10.5281/zenodo.19360820](https://doi.org/10.5281/zenodo.19360820)

*Interested in a vulnerability audit for your NISQ workflow? See the [one-pager](docs/OnePager_v1.1_EN.pdf).*

## License

MIT — see [LICENSE](LICENSE).
