# MolFuzzy 2.0.11

**Software archive** · VERSIONICS-2026-0001 · [Download the source and wheel](https://github.com/VERSIONICS/VERSIONICS-2026-0001/releases/tag/v2.0.11) · [Software catalog](https://versionics.github.io/Software-Catalog/)

MolFuzzy scores alternatives from fuzzy preference matrices and reports expert consensus. It can also compute a traversal through the alternatives. The traversal order and the preference ranking answer different questions.

## Install and run

Use Python 3.9 or later in an activated virtual environment. From the extracted folder containing `pyproject.toml`, run the following commands. Pip installs NumPy 1.24 or later as needed.

```shell
python -m pip install .
python -m molfuzzy run examples/lean_energy_scenario.json --json --output result.json
python examples/lean_energy_case_study.py
```

Use a fresh output filename for each run. The case study also displays the optional traversal. The matrices are inherited examples for illustration. Their empirical origin is undocumented, so the resulting scores do not measure industrial outcomes.

For the optional TOPSIS comparison, install `python -m pip install ".[interop]"` and run `python examples/interop_pymcdm_example.py`.

## Credit and source

Ruobing Wang and Xingzhi Wang. *MolFuzzy*, version 2.0.11. [Version DOI](https://doi.org/10.5281/zenodo.23913957) · [All versions](https://doi.org/10.5281/zenodo.23912806) · [Upstream release](https://github.com/fdhdfgfdfdg/MolFuzzy/releases/tag/v2.0.11)

This curated source archive preserves the original 14 Python modules and the three example files byte for byte. It uses a shorter README and reduced packaging metadata. It omits upstream builds, tests, logs and additional documentation. The original software DOI identifies the upstream release. The VERSIONICS source snapshot and rebuilt wheel have their own checksums in the release assets. The earlier [version 1.0.0 source](https://github.com/wangfengyi2001-cmyk/molfuzzy-/tree/6bd202dfa6f6b5763102c31645b4b946ceba7d0b) credits Fengyi Wang.

[MIT License](LICENSE) · Copyright (c) 2026 MolFuzzy contributors

## Reproduction notes

The [original release](https://github.com/fdhdfgfdfdg/MolFuzzy/tree/df02bbb9e70935b331f63c3be9c5a1e02dfc1851) is the reference for the computational modules. For an isolated installation, download the VERSIONICS wheel and example JSON from the [release](https://github.com/VERSIONICS/VERSIONICS-2026-0001/releases/tag/v2.0.11) and run these commands in their download directory.

```shell
python -m pip install molfuzzy-2.0.11-1versionics-py3-none-any.whl
python -m molfuzzy run lean_energy_scenario.json
python -m molfuzzy robustness lean_energy_scenario.json --trials 100 --seed 42 --json
```

The example ranks SMRT, SCH, AI, MNT and JTM in descending order. With seed 42, 80 of 100 single-cell perturbations retained the full ordering and SMRT stayed in the top group in all 100. See [run details](CHECKS.md). For source-level tests, use the test suite at the exact upstream commit above.
