# Cubit

**A 3D Virtual Fitting Web Application for Accurate Size Recommendation and Reducing Exchanges in Fashion E-Commerce**

Cubit is a web application concept that lets an online shopper see how a garment in a chosen size fits their own body, live through the camera, and then recommends a size with a calibrated confidence level.

> **Tagline:** Every inch counts. See your size before you buy.

## Status

**Proposal stage (KH6002CMD Project Discovery).** The prototype is planned but not yet built. This repository currently holds the project proposal portfolio (LaTeX source). Prototype code will be added in Project Discovery 2.

## Project details

| | |
|---|---|
| Student | Sherif Mohamed Ibrahim Hafez (ID 202301468) |
| Module | KH6002CMD Project Discovery, Coventry University (Knowledge Hub / TKH) |
| Supervisor | Dr Nada GabAllah |
| Second supervisor | Donia Mohamed |
| Ethics application | Reference 112 (approval pending; no data is collected until approved) |

## Planned approach (not yet implemented)

- Web application with adaptive device tiers (basic, standard live mirror, premium)
- 3D body twin scaled by the shopper's real height
- Per-size garment and fabric fit simulation, run offline
- Live camera view in which each size keeps its true dimensions
- Size recommendation with calibrated confidence

Planned tools: JavaScript, Three.js, MediaPipe, MHR, Blender.

## Repository structure

```
report/      LaTeX source of the proposal portfolio (main.tex, chapters/, references.bib)
docs/        Supporting documents (to be added)
prototype/   Reserved for prototype code (Project Discovery 2)
```

## Building the report

Requires a LaTeX distribution (or Overleaf).

```bash
cd report
latexmk -pdf main.tex
```

## Data and privacy

No participant data, photographs or video are stored in this repository.

## Copyright

The copyright of this project and any product developed as part of it belongs to Coventry University.
