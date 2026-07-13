# KSPP — Known-Source Pseudopotential Package

Pseudopotentials for KS-DFT. Curated collection of tested pseudopotentials and PAW datasets from [PseudoDojo](https://www.pseudo-dojo.org/) and the [GBRV library](https://www.physics.rutgers.edu/gbrv/), organized by pseudopotential family, table, exchange–correlation functional, accuracy level, and file format.

Each table directory includes a local `README.md` with further details. **Always cite the original publication(s) for the specific table you use** (see [Publications to cite](#publications-to-cite)).

## Repository layout

```
norm-conserving/   # ONCVPSP norm-conserving tables (PseudoDojo)
ultrasoft/         # GBRV ultrasoft (Vanderbilt USPP) potentials
paw/               # JTH and GBRV PAW atomic datasets
```

Within each table, paths follow:

```
<table>/<XC>/<accuracy>/<format>/<Element>.<ext>
```

Example (Quantum ESPRESSO, PBE, standard): `norm-conserving/nc-sr-04/PBE/standard/upf/Si.upf`

GBRV ultrasoft example: `ultrasoft/gbrv-v1.5/PBE/standard/upf/al_pbe_v1.uspp.F.UPF`

---

## Pseudopotential folders

### Norm-conserving (PseudoDojo / ONCVPSP)

| Folder | Description | Formats |
| --- | --- | --- |
| [norm-conserving/nc-sr-05](norm-conserving/nc-sr-05) | NC SR, ONCVPSP v0.5 (latest PBE updates) | psp8, upf, psml |
| [norm-conserving/nc-sr-04](norm-conserving/nc-sr-04) | NC SR, ONCVPSP v0.4.1 (reference table) | psp8, upf, psml |
| [norm-conserving/nc-fr-04](norm-conserving/nc-fr-04) | NC FR, ONCVPSP v0.4 (fully relativistic / SOC) | psp8, upf, psml |
| [norm-conserving/nc-sr-04-3plus](norm-conserving/nc-sr-04-3plus) | NC SR, Ln³⁺ lanthanides (f frozen in core) | psp8, upf, psml |
| [norm-conserving/nc-sr](norm-conserving/nc-sr) | NC SR, ONCVPSP v0.3 (legacy) | psp8, upf |

Overview: [norm-conserving](norm-conserving)

### Ultrasoft (GBRV)

| Folder | Description | Formats |
| --- | --- | --- |
| [ultrasoft/gbrv-v1.5](ultrasoft/gbrv-v1.5) | GBRV ultrasoft library v1.5 | upf, uspp |

Overview: [ultrasoft](ultrasoft)

### PAW

| Folder | Description | Formats |
| --- | --- | --- |
| [paw/jth-v1.1](paw/jth-v1.1) | JTH PAW v1.1 (PseudoDojo) | xml, upf |
| [paw/jth-v1.0](paw/jth-v1.0) | JTH PAW v1.0 (PseudoDojo) | xml |
| [paw/gbrv-v1.5](paw/gbrv-v1.5) | GBRV PAW v1.5 | paw, xml |

Overview: [paw](paw)

---

## Publications to cite

Cite the paper(s) corresponding to the library and table you use.

### PseudoDojo norm-conserving tables

Used for: `norm-conserving/nc-sr-05`, `nc-sr-04`, `nc-fr-04`, `nc-sr-04-3plus`, `nc-sr`

| Reference | When to cite |
| --- | --- |
| M. J. van Setten, M. Giantomassi, E. Bousquet, M. J. Verstraete, D. R. Hamann, X. Gonze, G.-M. Rignanese, [*The PseudoDojo: Training and grading a 85 element optimized norm-conserving pseudopotential table*](https://doi.org/10.1016/j.cpc.2018.01.012), Comput. Phys. Commun. **226**, 39–54 (2018). [arXiv:1710.10138](https://arxiv.org/abs/1710.10138) | All PseudoDojo NC tables |
| D. R. Hamann, [*Optimized norm-conserving Vanderbilt pseudopotentials*](https://doi.org/10.1103/PhysRevB.88.085117), Phys. Rev. B **88**, 085117 (2013) | ONCVPSP generation method |
| [arXiv:2305.17274](https://arxiv.org/abs/2305.17274) | `nc-sr-05` v0.5 PBE updates |
| A. García, M. Verstraete, Y. Pouillon, J. Junquera, [*The PSML format and library for norm-conserving pseudopotential data curation and interoperability*](https://doi.org/10.1016/j.cpc.2018.02.011), Comput. Phys. Commun. **227**, 51–71 (2018) | When using `.psml` files |

### JTH PAW tables (PseudoDojo)

Used for: `paw/jth-v1.0`, `paw/jth-v1.1`

| Reference | When to cite |
| --- | --- |
| F. Jollet, M. Torrent, N. Holzwarth, [*Generation of Projector Augmented-Wave atomic data: A 71 element validated table in the XML format*](https://doi.org/10.1016/j.cpc.2013.12.023), Comput. Phys. Commun. **185**, 1246–1252 (2014). [arXiv:1309.7274](https://arxiv.org/abs/1309.7274) | JTH PAW datasets |

### GBRV ultrasoft and PAW tables

Used for: `ultrasoft/gbrv-v1.5`, `paw/gbrv-v1.5`

| Reference | When to cite |
| --- | --- |
| K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, [*Pseudopotentials for high-throughput DFT calculations*](https://doi.org/10.1016/j.commatsci.2013.08.053), Comput. Mater. Sci. **81**, 446–452 (2014). [arXiv:1305.5973](https://arxiv.org/abs/1305.5973) | All GBRV potentials |
| J. W. Bennett et al., [*Hubbard U values derived from GBRV pseudopotentials*](https://doi.org/10.1016/j.commatsci.2019.109137), Comput. Mater. Sci. **170**, 109137 (2019) | If using GBRV-derived Hubbard *U* workflow |
| D. Vanderbilt, [*Soft self-consistent pseudopotentials in a generalized eigenvalue formalism*](https://doi.org/10.1103/PhysRevB.41.7892), Phys. Rev. B **41**, 7892 (1990) | GBRV ultrasoft (USPP) formalism |
| P. E. Blöchl, [*Projector augmented-wave method*](https://doi.org/10.1103/PhysRevB.50.17953), Phys. Rev. B **50**, 17953 (1994) | GBRV PAW datasets |

### Validation frameworks (optional)

| Reference | When to cite |
| --- | --- |
| K. Lejaeghere et al., [*Reproducibility in density functional theory calculations of solids*](https://doi.org/10.1126/science.aad3000), Science **351**, aad3000 (2016) | Δ-gauge validation (PseudoDojo) |

---

## Upstream sources

| Library | Website | License |
| --- | --- | --- |
| PseudoDojo | [pseudo-dojo.org](https://www.pseudo-dojo.org/) | See [pseudo_dojo](https://github.com/abinit/pseudo_dojo) |
| GBRV | [physics.rutgers.edu/gbrv](https://www.physics.rutgers.edu/gbrv/) | GPL |

## Format quick reference

| Extension | Typical codes |
| --- | --- |
| `.upf` | Quantum ESPRESSO, ABINIT, … |
| `.psp8` | ABINIT |
| `.psml` | SIESTA, ABINIT |
| `.xml` | ABINIT (PAW) |
| `.paw` | ABINIT (PAW native) |
| `.uspp` | JDFTx, Vanderbilt USPP codes |
