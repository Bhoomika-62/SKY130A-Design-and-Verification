# SKY130A Design and Verification — Study Repository

This repository is a study/adaptation of the **SKY130A-Design-and-Verification** project by
[Bhoomika-62](https://github.com/Bhoomika-62/SKY130A-Design-and-Verification). It is intended for learning
and for documenting my own understanding and verification runs. The upstream files and their
technical contents have not been represented as independently authored work.

## Scope

The repository is organized around four laboratory areas:

| Lab | Topic | What to study |
|---|---|---|
| `Lab1_inverter/` | CMOS inverter | Schematic capture, testbench, simulation, layout, extraction and LVS comparison |
| `Lab2_and/` | AND standard cell | Reading the SKY130 standard-cell GDS, inspecting layout and associated connectivity/netlists |
| `Lab3_drc/` | Design Rule Checking | Width, spacing, area, via, well/tap, device, antenna and density rule examples |
| `Lab4_lvs/` | Layout Versus Schematic | Comparing extracted/layout netlists with reference schematics across exercises |

`Resources/` contains workshop figures and supporting material. Preserve the directory structure:
many EDA configuration files and scripts expect relative paths.

## Tools and technology

The examples target the SkyWater SKY130A process and commonly use:
- **Magic** — layout viewing/editing and extraction
- **Xschem** — schematic capture
- **ngspice** — circuit simulation
- **Netgen** — LVS netlist comparison
- **SKY130A PDK / Open_PDKs** — process technology files and device libraries

Tool versions and PDK installation paths can affect whether older workshop scripts run unchanged.
Check the local `.magicrc`, `xschemrc`, and Netgen setup files before running a flow.

## Suggested study workflow

1. Read the original workshop notes in `README_UPSTREAM.md`.
2. Open the inverter schematic in `Lab1_inverter/xschem/`, inspect the generated SPICE netlist,
   then compare it with the extracted layout netlist.
3. Explore the AND-cell layout and supporting netlists in `Lab2_and/`.
4. Work through the DRC examples in `Lab3_drc/`; record the rule being demonstrated and the
   result you observe in your own tool run.
5. Work through the LVS exercises in `Lab4_lvs/`; distinguish matching and non-matching
   comparisons and explain the cause from the actual report.
6. Add your own screenshots, command history, observations and tool versions only after
   reproducing the results locally.

## Personal experiment log

For each exercise, document:
- Objective
- Input files and tool/PDK versions
- Commands or GUI steps used
- Expected result
- Actual result (include your own log or screenshot)
- Explanation of any DRC/LVS mismatch and how it was resolved

Do not claim a DRC-clean or LVS-matching result unless you have run the corresponding check.

## Attribution and licensing

- Upstream repository: https://github.com/Bhoomika-62/SKY130A-Design-and-Verification
- Workshop information: https://www.vlsisystemdesign.com/physical-verification-using-sky130/
- The upstream README acknowledges R. Timothy Edwards and Kunal Ghosh for workshop creation/support.
- A copy of the upstream README is retained as `README_UPSTREAM.md` for provenance.
- The supplied archive contains an Apache License 2.0 file under `Lab3_drc/`. That license
  clearly applies to the material it accompanies; do **not** assume it automatically licenses
  every file in the repository. Check each file's origin and applicable terms before redistributing
  the full repository publicly. Retain existing notices and licenses.

## What is different in this study copy?

This copy adds this study-oriented README and a personal experiment-log template. The original
technical design/layout/netlist files are retained as supplied so their provenance and behavior
are not obscured. Add original work by making and documenting your own design changes and
re-running the verification flows.
