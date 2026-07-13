# GBRV ultrasoft (USPP v1.5)

Ultrasoft pseudopotentials from the GBRV library (Garrity, Bennett, Rabe, Vanderbilt),
optimized for high-throughput DFT with low computational cost and validated against
all-electron WIEN2k calculations.

## Properties

- **Kind:** Ultrasoft (Vanderbilt USPP)
- **Generator:** Vanderbilt ultrasoft pseudopotential code
- **Version:** 1.5 (August 2019)
- **Elements:** H–Bi (excluding noble gases He, Ne, Ar, Kr, Xe, and Po–Rn)
- **XC functionals:** PBE, PBEsol, LDA
- **File formats:** UPF (Quantum ESPRESSO), native `.uspp` (JDFTx and legacy codes)

## Directory layout

```
gbrv-v1.5/
  <XC>/
    standard/
      <format>/
        <element>_<xc>_v<ver>.uspp.F.UPF
```

Example: `PBE/standard/upf/al_pbe_v1.uspp.F.UPF`

### Format guide

- **upf** — Unified Pseudopotential Format for Quantum ESPRESSO
- **uspp** — Native Vanderbilt binary format (JDFTx, some legacy plane-wave codes)

## Notes

- PBE potentials are fully tested; LDA and PBEsol variants use the same generation inputs with different XC functionals and were not tested as extensively.
- PBEsol is only available in UPF format on the GBRV website.
- Version numbers in filenames (v1, v1.2, v1.4, v1.5) reflect per-element updates documented on the GBRV site.

## References

- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt,
  *Pseudopotentials for high-throughput DFT calculations*,
  Comput. Mater. Sci. **81**, 446–452 (2014).
  [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053) ·
  [arXiv:1305.5973](https://arxiv.org/abs/1305.5973)

- J. W. Bennett et al.,
  *Hubbard U values derived from GBRV pseudopotentials*,
  Comput. Mater. Sci. **170**, 109137 (2019).
  [doi:10.1016/j.commatsci.2019.109137](https://doi.org/10.1016/j.commatsci.2019.109137)

- D. Vanderbilt,
  *Soft self-consistent pseudopotentials in a generalized eigenvalue formalism*,
  Phys. Rev. B **41**, 7892 (1990).
  [doi:10.1103/PhysRevB.41.7892](https://doi.org/10.1103/PhysRevB.41.7892)

---

Source: [physics.rutgers.edu/gbrv](https://www.physics.rutgers.edu/gbrv/) · License: GPL
