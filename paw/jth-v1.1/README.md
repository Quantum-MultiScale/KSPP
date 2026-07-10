# PAW (JTH v1.1)

Updated JTH PAW library with extended XC support (PBE, PBEsol, LDA) and both XML and UPF formats. Scalar-relativistic generation; recommended over v1.0 for new PAW calculations on pseudo-dojo.org.

## Properties

- **Kind:** Projector Augmented-Wave (PAW) atomic datasets
- **Generator:** ATOMPAW / JTH v1.1
- **Elements:** Extended periodic table (see files in each subset)
- **XC functionals:** PBE, PBEsol, LDA
- **Accuracy levels:** standard, stringent
- **File formats:** xml, upf

## Directory layout

```
jth-v1.1/
  <XC>/
    <accuracy>/
      <format>/
        <Element>.<ext>
```

Example: `PBE/standard/psp8/Si.psp8`

### Format guide

- **xml** — ABINIT PAW XML format
- **upf** — Unified Pseudopotential Format (Quantum ESPRESSO and others)

## Notes

- Distributed via PseudoDojo; upstream development continues in the ABINIT paw_jth_datasets repository.

## References

- F. Jollet, M. Torrent, N. Holzwarth, *Generation of Projector Augmented-Wave atomic data: A 71 element validated table in the XML format*, Comput. Phys. Commun. **185**, 1246–1252 (2014). [doi:10.1016/j.cpc.2013.12.023](https://doi.org/10.1016/j.cpc.2013.12.023)
- JTH dataset repository: [github.com/abinit/paw_jth_datasets](https://github.com/abinit/paw_jth_datasets)

## General PseudoDojo references

- K. Lejaeghere et al., *Reproducibility in density functional theory calculations of solids*, Science **351**, aad3000 (2016). [doi:10.1126/science.aad3000](https://doi.org/10.1126/science.aad3000)
- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, *Pseudopotentials for high-throughput DFT calculations*, Comput. Mater. Sci. **81**, 446–452 (2013). [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)
- A. García et al., *The PSML format and library for norm-conserving pseudopotential data curation*, Comput. Phys. Commun. **227**, 51–71 (2018). [doi:10.1016/j.cpc.2018.02.011](https://doi.org/10.1016/j.cpc.2018.02.011)

---

Source: [pseudo-dojo.org](https://www.pseudo-dojo.org/) · Project: [github.com/abinit/pseudo_dojo](https://github.com/abinit/pseudo_dojo)
