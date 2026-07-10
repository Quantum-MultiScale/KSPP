# PAW (JTH v1.0)

PAW atomic datasets from the JTH table (Jollet–Torrent–Holzwarth). Provides PBE and LDA (PW) datasets in standard and stringent accuracy levels.

## Properties

- **Kind:** Projector Augmented-Wave (PAW) atomic datasets
- **Generator:** ATOMPAW / JTH v1.0
- **Elements:** 71 elements (original JTH table coverage)
- **XC functionals:** PBE, LDA
- **Accuracy levels:** standard, stringent
- **File formats:** xml

## Directory layout

```
jth-v1.0/
  <XC>/
    <accuracy>/
      <format>/
        <Element>.<ext>
```

Example: `PBE/standard/psp8/Si.psp8`

### Format guide

- **xml** — ABINIT PAW XML format

## Notes

- PAW datasets are not norm-conserving pseudopotentials; they require a PAW-capable code (ABINIT, VASP, etc.).
- XML is the native ABINIT PAW format.

## References

- F. Jollet, M. Torrent, N. Holzwarth, *Generation of Projector Augmented-Wave atomic data: A 71 element validated table in the XML format*, Comput. Phys. Commun. **185**, 1246–1252 (2014). [doi:10.1016/j.cpc.2013.12.023](https://doi.org/10.1016/j.cpc.2013.12.023) · [arXiv:1309.7274](https://arxiv.org/abs/1309.7274)

## General PseudoDojo references

- K. Lejaeghere et al., *Reproducibility in density functional theory calculations of solids*, Science **351**, aad3000 (2016). [doi:10.1126/science.aad3000](https://doi.org/10.1126/science.aad3000)
- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt, *Pseudopotentials for high-throughput DFT calculations*, Comput. Mater. Sci. **81**, 446–452 (2013). [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)
- A. García et al., *The PSML format and library for norm-conserving pseudopotential data curation*, Comput. Phys. Commun. **227**, 51–71 (2018). [doi:10.1016/j.cpc.2018.02.011](https://doi.org/10.1016/j.cpc.2018.02.011)

---

Source: [pseudo-dojo.org](https://www.pseudo-dojo.org/) · Project: [github.com/abinit/pseudo_dojo](https://github.com/abinit/pseudo_dojo)
