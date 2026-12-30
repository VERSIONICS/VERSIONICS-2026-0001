# MolFuzzy 2.0.11 · archive checks

Checks performed on 30 December 2026 using Linux x86-64, CPython 3.12.16, NumPy 2.3.5 and pytest 8.4.2. These are software archive checks. This record makes no claim of editorial acceptance.

| Check | Outcome |
| --- | --- |
| Original distribution vs upstream tag v2.0.11 | 98 of 98 files identical by Git blob ID |
| Curated snapshot vs original | 14 Python modules, three examples and MIT license unchanged |
| Source test run | 252 passed |
| Original installed wheel | 252 passed |
| VERSIONICS installed wheel | 252 passed |
| Example | Identical preference scores for all three runs |
| Seeded robustness check | All 100 trial records reproduced for the VERSIONICS wheel |

All three runs use the same upstream test suite. Counts describe repeated executions of the same cases. The installed-wheel runs imported the package outside the source tree. The example and perturbation outputs matched the reference after excluding Python and platform version strings. Only Linux was tested here. The optional TOPSIS integration was outside these checks.

The software is distributed under the original MIT license. This snapshot includes a reduced package description and citation metadata. The wheel has the build tag `1versionics` to distinguish it from the upstream build. Check release downloads with `sha256sum -c SHA256SUMS.txt` from a directory containing all three listed files.
