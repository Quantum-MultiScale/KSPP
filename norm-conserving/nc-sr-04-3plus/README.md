# NC SR 3+ (ONCVPSP v0.4, lanthanides)

Lanthanide pseudopotentials for use in the 3+ oxidation state only. f electrons are frozen in the core. Cutoff hints are based on nitride lattice-parameter convergence.

## Properties

- **Kind:** Norm-conserving, scalar relativistic, Ln³⁺ configuration
- **Generator:** ONCVPSP v0.4
- **Elements:** Lanthanides (Ce–Lu subset)
- **XC functionals:** PBE
- **Accuracy levels:** standard
- **File formats:** psp8, upf, psml

## Directory layout

```
nc-sr-04-3plus/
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

- Do not use for elemental or metallic lanthanide calculations with f in valence.
- Only standard accuracy is available for this table.

## References

- M. J. van Setten et al., *The PseudoDojo: Training and grading a 85 element optimized norm-conserving pseudopotential table*, Comput. Phys. Commun. **226**, 39–54 (2018). [doi:10.1016/j.cpc.2018.01.012](https://doi.org/10.1016/j.cpc.2018.01.012)
- Eric Bousquet contributed the lanthanide entries; see PseudoDojo contributors at [pseudo-dojo.org/about.html](https://www.pseudo-dojo.org/about.html).

## General PseudoDojo references

- K. Lejaeghere et al., *Reproducibility in density functional theory calculations of solids*, Science **351**, aad3000 (2016). [doi:10.1126/science.aad3000](https://doi.org/10.1126/science.aad3000)
- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, *Pseudopotentials for high-throughput DFT calculations*, Comput. Mater. Sci. **81**, 446–452 (2013). [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)
- A. García et al., *The PSML format and library for norm-conserving pseudopotential data curation*, Comput. Phys. Commun. **227**, 51–71 (2018). [doi:10.1016/j.cpc.2018.02.011](https://doi.org/10.1016/j.cpc.2018.02.011)

---

Source: [pseudo-dojo.org](https://www.pseudo-dojo.org/) · Project: [github.com/abinit/pseudo_dojo](https://github.com/abinit/pseudo_dojo)
