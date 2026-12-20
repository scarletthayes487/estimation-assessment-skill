# Estimation Assessment (Codex skill)

A Codex skill for designing and scoring order-of-magnitude estimation assessments: Fermi estimation exercises, guess-the-size question banks, and calibration practice for lessons and interviews.

## What it does

- Scores estimates with log-ratio error, which stays fair from a bumblebee bat to a brachiosaurus.
- Teaches anchor-based feedback in factors ("3x too small") instead of absolute differences.
- Audits question banks for verified true values and precise variant names.
- Generates daily warm-ups from a free daily estimation set with sourced target sizes.

## Install

Copy `skills/estimation-assessment/` into your Codex skills directory, or install the plugin bundle from this repository.

## Scoring bands

| Log-ratio error | Band |
|---|---|
| <= 0.097 | Spot-on (within about 25%) |
| <= 0.3 | Close (within 2x) |
| <= 0.5 | In range (within about 3.2x) |
| <= 1.0 | Right order of magnitude |
| > 1.0 | Off scale |

## License

MIT. The daily estimation data referenced by the skill comes from Magnitudle, a free daily estimation game.
