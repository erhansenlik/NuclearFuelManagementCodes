# HUNEM_RPM and *In Core Fuel Management and AI Applications*

**Book author:** Dr. Erhan ŞENLİK
**Thesis supervisor:** Prof. Dr. Mehmet Tombakoğlu

This repository contains the university textbook and compiled software for its
fuel-management workbench. The program packages keep `DRAFT` in their file
names; the open checks are listed below. The software implements
reduced teaching models; its example results are not plant-qualified
reactor predictions.

> **Note to the reader.** The Opus 5.6 model was used in the preparation of
> this book. There may be errors in the calculations and statements.

![Fuel assemblies in the workbench](images/core3d-power.png)

## Book and reader programs

- [Textbook PDF](book/In_Core_Fuel_Management_and_AI_Applications.pdf)
- [Python reader examples and input data](book/HUNEM_Reader_Examples.zip)
- [Current PDF visual check and its limits](book/PDF_VISUAL_QA_2027-01-01.md)
- [Lamarsh citation check, 10 November 2026](book/editorial/LAMARSH_CITATION_AUDIT_2026-11-10.md)
- [Exact-text screen of the current PDF, 12 sources](book/editorial/FULL_TEXT_EXACT_MATCH_AUDIT_2027-01-01.json)
- [Source-to-claim review ledger and open items](book/editorial/ATIF_IDDIA_KONTROLU.csv)

The 271-page book develops the fuel cycle, transport and diffusion theory,
nodal methods, depletion, numerical methods, fuel management and AI
applications. The reader archive contains 19 tested Python teaching
programs, including a 17-case square-core AI screening study. Extract it
and run `python3 book/editorial/verify_reader_programs.py` from its top
directory. Follow the archive README's `uv` setup first; the pinned NumPy
dependency needs network access on its first run. The extracted check passed
19/19 programs and 5/5 generated-data
comparisons on the author's system. The new transient pellet example checks
shell energy conservation across three time methods. The AI study's five held-out patterns
show a false-safe peak-power prediction; a surrogate result is not a core
acceptance calculation.
The transport chapter also includes a runnable two-bin example showing why a
fixed group speed can miss a neutron-density change during a spectral shift.
The fuel-cycle chapter derives a post-discharge parent-daughter cooling chain
and checks its heat output with an independently integrated Python example.
The isotopic-evolution chapter now derives a cumulative conversion ratio from
produced and consumed fissile atoms, with a checked Python calculation.

## Workbench binaries

| Package | Platform | Current check |
| --- | --- | --- |
| [HUNEM_RPM_Linux_x86_64_DRAFT.zip](downloads/HUNEM_RPM_Linux_x86_64_DRAFT.zip) | Linux x86-64, glibc 2.28+ | Headless commands and solver integrations ran on TRUBA. |
| [HUNEM_RPM_macOS_x86_64_DRAFT.zip](downloads/HUNEM_RPM_macOS_x86_64_DRAFT.zip) | macOS x86-64 | Local launch and example checks passed. |
| [HUNEM_RPM_Windows_x86_64_DRAFT.zip](downloads/HUNEM_RPM_Windows_x86_64_DRAFT.zip) | Windows x86-64 | Cross-compiled; no Windows host execution yet. |

The workbench writes inputs, starts configured external solvers and reads
their outputs. A binary must match the host operating system. For remote
TRUBA work, configure an authorized SSH run root and obey the cluster's
scheduling policy.

## Acknowledgment

The numerical calculations reported in this book were partially performed at
TÜBİTAK ULAKBİM, High Performance and Grid Computing Center (TRUBA resources).

## Open items

- No licensed MCNP or Serpent run and no plant-measurement validation exists.
- The Windows workbench has not been run on a Windows computer.
- Open source-to-claim rows are listed in the ledger.
- The book derives from the author's master's thesis. The author states that
  the thesis permission text is held at Hacettepe University.
- The original training data behind the assembly networks belong to
  the Department of Nuclear Engineering at Hacettepe University and are not
  included here. Anyone who wishes to use these data may request permission
  from Hacettepe University.

## Numerical solver binaries

| Package | Included executables | Current check |
| --- | --- | --- |
| [Reviewed Linux slab and square solvers](downloads/HUNEM_RPM_reviewed_solvers_Linux_x86_64_DRAFT.zip) | `1dNodal`, `rpm` | Direct and HUNEM_RPM runs passed on TRUBA; reduced-model numerical outputs agreed with the reviewed macOS cases. |
| [Reviewed macOS slab and square solvers](downloads/HUNEM_RPM_reviewed_solvers_macOS_x86_64_DRAFT.zip) | `1dNodal`, `rpm` | Local reviewed cases passed; compatible GNU Fortran runtime required. |
| [Linux genetic solvers](downloads/HUNEM_RPM_GA_Linux_x86_64_DRAFT.zip) | Standard, antithetic walk, antithetic initialization | GNU Fortran 11.3.1 builds; each completed a two-iteration HUNEM_RPM run on TRUBA. Full optimization and plant validation remain open. |
| [Linux RPM-Hex solver](downloads/HUNEM_RPM_Hex_Linux_x86_64_DRAFT.zip) | `rpmhex` | HUNEM_RPM parsed a completed teaching run; its 31.129272% power-map RMS mismatch is an output, not a validated plant state. The book's Figure 20.4 shows a different, archived run (38.9%). |

The genetic executables in this archive use GNU Fortran and require compatible
system runtime libraries, including `libgfortran.so.5` and `libquadmath.so.0`.
The included README names the complete set. They do not contain NVIDIA HPC SDK
runtime components. Package README and license files must accompany each executable.

The MCNP and Serpent input decks in the reader archive are teaching inputs.
The bundled MCNP output-format fixture is constructed, and the book's F4
volume-conversion example uses an explicitly assumed reaction rate.
Their executables and nuclear-data libraries are not supplied. A reader who
has the required software license and compatible data may run the decks in
their own installation. No licensed MCNP or Serpent calculation is claimed
in the book.

No Fortran, C or Rust source code is included. A check of the fetched main-branch
history and all 17 historical ZIP blobs found no files with those source
extensions inside the repository or archives. The original Python teaching
programs are included for readers. See [SHA256SUMS](SHA256SUMS) for exact file
identities and [LICENSE](LICENSE) for the project-authored software notice.
