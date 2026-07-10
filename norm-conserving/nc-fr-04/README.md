# NC FR (ONCVPSP v0.4)

Fully relativistic norm-conserving potentials for spin–orbit and related calculations. Available for PBE and PBEsol in standard and stringent accuracy levels.

## Properties

- **Kind:** Norm-conserving, fully relativistic (SOC-capable)
- **Generator:** ONCVPSP v0.4
- **Elements:** ~85 elements
- **XC functionals:** PBE, PBEsol
- **Accuracy levels:** standard, stringent
- **File formats:** psp8, upf, psml

## Directory layout

```
nc-fr-04/
  <XC>/
    <accuracy>/
      <format>/
        <Element>.<ext>
```

Example: `PBE/standard/psp8/Si.psp8`

### Format guide

- **psp8** — ABINIT norm-conserving format
- **upf** — Unified Pseudopotential Format (Quantum ESPRESSO and others)
- **psml** — PSML 1.1 XML format (SIESTA, ABINIT)

## Notes

- Use these potentials when scalar-relativistic treatment is insufficient (e.g. heavy elements, SOC).
- LDA is not provided for this table on pseudo-dojo.org.

## References

- M. J. van Setten et al., *The PseudoDojo: Training and grading a 85 element optimized norm-conserving pseudopotential table*, Comput. Phys. Commun. **226**, 39–54 (2018). [doi:10.1016/j.cpc.2018.01.012](https://doi.org/10.1016/j.cpc.2018.01.012)
- D. R. Hamann, *Optimized norm-conserving Vanderbilt pseudopotentials*, Phys. Rev. B **88**, 085117 (2013). [doi:10.1103/PhysRevB.88.085117](https://doi.org/10.1103/PhysRevB.88.085117)

## General PseudoDojo references

- K. Lejaeghere et al., *Reproducibility in density functional theory calculations of solids*, Science **351**, aad3000 (2016). [doi:10.1126/science.aad3000](https://doi.org/10.1126/science.aad3000)
- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, *Pseudopotentials for high-throughput DFT calculations*, Comput. Mater. Sci. **81**, 446–452 (2013). [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)
- A. García et al., *The PSML format and library for norm-conserving pseudopotential data curation*, Comput. Phys. Commun. **227**, 51–71 (2018). [doi:10.1016/j.cpc.2018.02.011](https://doi.org/10.1016/j.cpc.2018.02.011)

---

Source: [pseudo-dojo.org](https://www.pseudo-dojo.org/) · Project: [github.com/abinit/pseudo_dojo](https://github.com/abinit/pseudo_dojo)
