# NC SR (ONCVPSP v0.5)

Latest scalar-relativistic norm-conserving table from PseudoDojo. Version 0.5 updates the PBE potentials for Ba, Bi, I, Pb, Po, Rb, Rn, S, Te, Tl, and Xe following systematic benchmarking. For LDA and PBEsol at this generation level, use the nc-sr-04 (v0.4.1) table instead.

## Properties

- **Kind:** Norm-conserving, scalar relativistic
- **Generator:** ONCVPSP v0.5
- **Elements:** ~85 elements (H–Bi, full table where available)
- **XC functionals:** PBE
- **Accuracy levels:** standard, stringent
- **File formats:** psp8, upf, psml

## Directory layout

```
nc-sr-05/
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

- All ONCVPSP potentials use non-linear core corrections (NLCC).
- Some v0.5 PBE files on the website may be affected by a known ONCVPSP bug (Bi, Pb, Po, Rn, Te, Tl); verify critical calculations against corrected upstream files if needed.

## References

- M. J. van Setten et al., *The PseudoDojo: Training and grading a 85 element optimized norm-conserving pseudopotential table*, Comput. Phys. Commun. **226**, 39–54 (2018). [doi:10.1016/j.cpc.2018.01.012](https://doi.org/10.1016/j.cpc.2018.01.012) · [arXiv:1710.10138](https://arxiv.org/abs/1710.10138)
- Benchmark motivating v0.5 updates: [arXiv:2305.17274](https://arxiv.org/abs/2305.17274)
- D. R. Hamann, *Optimized norm-conserving Vanderbilt pseudopotentials*, Phys. Rev. B **88**, 085117 (2013). [doi:10.1103/PhysRevB.88.085117](https://doi.org/10.1103/PhysRevB.88.085117)

## General PseudoDojo references

- K. Lejaeghere et al., *Reproducibility in density functional theory calculations of solids*, Science **351**, aad3000 (2016). [doi:10.1126/science.aad3000](https://doi.org/10.1126/science.aad3000)
- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, *Pseudopotentials for high-throughput DFT calculations*, Comput. Mater. Sci. **81**, 446–452 (2013). [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)
- A. García et al., *The PSML format and library for norm-conserving pseudopotential data curation*, Comput. Phys. Commun. **227**, 51–71 (2018). [doi:10.1016/j.cpc.2018.02.011](https://doi.org/10.1016/j.cpc.2018.02.011)

---

Source: [pseudo-dojo.org](https://www.pseudo-dojo.org/) · Project: [github.com/abinit/pseudo_dojo](https://github.com/abinit/pseudo_dojo)
