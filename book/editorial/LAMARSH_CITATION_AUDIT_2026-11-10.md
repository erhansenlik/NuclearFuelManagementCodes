# Lamarsh–Baratta citation check — 10 November 2026

Source: user-supplied *Introduction to Nuclear Engineering*, third edition,
801 physical pages, SHA-256
`20742da8d4ee1e54f54eaa67027a3d8327541558d9a1e9e9d57afff3318dcf02`.
The checked 271-page draft PDF has SHA-256
`661e4c38a13cddc3c4dc58c2055a94f93b4fe2ba2fbc8f353dcfabac0e653a5e`.
Source page numbers below are physical PDF pages. This record summarizes checks;
it contains no reproduced source passages or figures.

| Citation in our source | Source location | Check |
|---|---|---|
| `03a-transport.tex:14` | Ch. 5, pp. 248–273; Sec. 10.10, p. 609 | Ch. 5 develops diffusion and moderation; Sec. 10.10 leaves detailed numerical transport solutions outside its scope. Our angular derivation is independent. |
| `02e-fuel-performance.tex:52` | Sec. 8.2, pp. 426–427 | Supports local charged-fragment deposition versus photon and neutron energy transported elsewhere. Our kernel and fractions are illustrative choices. |
| `02e-fuel-performance.tex:438` | Sec. 8.4, physical p. 447, Eq. 8.61 | Supports the mixed-mean coolant temperature and its use with a film coefficient. The source formula weights by density, heat capacity and velocity. Our enthalpy-flow definition reduces to a mass-flow-weighted temperature only under the stated constant-heat-capacity assumption. |
| `02d-isotopics.tex:116` | Sec. 4.2, printed p. 121 / PDF p. 139 | Defines conversion ratio as fissile atoms produced per fissile atom consumed. Our cumulative fixed-flux calculation and numbers are original; the source example is not reused. |
| `02d-isotopics.tex:346` | Sec. 7.5, pp. 395–401 | Supports iodine production and decay feeding xenon, xenon decay and flux-dependent removal, and the response to power changes. Our nonzero-step expression is independently derived. |
| `01b-physics.tex:207` | Sec. 7.4, pp. 383–390 | Supports distinct fuel, moderator and coolant temperature mechanisms and time scales. Our `1/k²` derivative follows from the displayed reactivity definition. |
| `01b-physics.tex:317` | Secs. 7.1–7.2, pp. 346–355 | Supports time-scale classes, neglect of depletion in short-time kinetics and the fixed-shape point-kinetics assumption. |
| `03-diffusion.tex:121` | Sec. 5.7, pp. 264–265, Eq. 5.37 | Supports the straight-line birth-to-absorption mean-square displacement interpretation of diffusion length. Our integral is worked independently. |
| `03-diffusion.tex:161` | Sec. 5.9, pp. 270–273, Eqs. 5.50 and 5.56–5.59 | Supports the distinction between integrated thermal flux and 2200 m/s reaction-rate-equivalent flux, with the stated 1/v qualification. |
| `02b-cycle.tex:518` | Secs. 7.1 and 7.6, pp. 346–348 and 407–411 | Supports different depletion and poison time scales, and recomputation of flux, inventories and critical boron across lifetime steps. Our BOC/MOC/EOC definitions are our operational formulation. |

All ten current Lamarsh citation points were checked at the limited scope
described above. The bibliography now includes Section 8.4. The current book
body (physical pp. 1–266) had zero normalized eight- and twelve-word exact
matches against the 801-page source in the thirteen-source screen recorded in
`FULL_TEXT_EXACT_MATCH_AUDIT_2026-11-10.json`.

These checks do not establish that every equation or figure is correct, that
all 801 source pages were read, or that paraphrases, translations and visual
similarities are absent. They do not grant publication rights. The supplied
source PDF is excluded from the distribution package.
