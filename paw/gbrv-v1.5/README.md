# GBRV PAW (v1.5)

Projector Augmented-Wave atomic datasets from the GBRV library, tested with ABINIT
and provided in native PAW and XML formats.

## Properties

- **Kind:** Projector Augmented-Wave (PAW) atomic datasets
- **Version:** 1.5
- **Elements:** H–Bi (same coverage as USPP table)
- **XC functionals:** PBE, LDA
- **File formats:** `.paw` (ABINIT native), `.xml` (ABINIT PAW XML)

## Directory layout

```
gbrv-v1.5/
  <XC>/
    standard/
      <format>/
        <element>_<xc>_v<ver>_abinit.paw[.xml]
```

Example: `PBE/standard/xml/si_pbe_v1_abinit.paw.xml`

### Format guide

- **paw** — ABINIT native PAW dataset format
- **xml** — ABINIT PAW XML format (same data, broader code compatibility)

## Notes

- XML files are equivalent to the `.paw` datasets in a different format (see GBRV site notes, September 2015).
- PBE PAW datasets are tested; LDA variants share generation inputs with a different XC functional.
- No bulk PBEsol PAW/XML archives are provided on the GBRV website.

## References

- K. F. Garrity, J. W. Bennett, K. M. Rabe, D. Vanderbilt,
  *Pseudopotentials for high-throughput DFT calculations*,
  Comput. Mater. Sci. **81**, 446–452 (2014).
  [doi:10.1016/j.commatsci.2013.08.053](https://doi.org/10.1016/j.commatsci.2013.08.053)

- PAW formalism: P. E. Blöchl,
  *Projector augmented-wave method*,
  Phys. Rev. B **50**, 17953 (1994).
  [doi:10.1103/PhysRevB.50.17953](https://doi.org/10.1103/PhysRevB.50.17953)

---

Source: [physics.rutgers.edu/gbrv](https://www.physics.rutgers.edu/gbrv/) · License: GPL
