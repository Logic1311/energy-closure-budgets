# Calibration-invariant Earth energy closure with an auxiliary heat inventory: exact temporal and uncertainty certificates

**Revision 4.0 — 27 November 2026.** AI-assisted research manuscript; human authorship and submission responsibility pending. Not peer reviewed.

## Current release

- [English manuscript (14 pages)](EarthEnergy_Closure_v4.0_manuscript.pdf)
- [Complete reproducibility archive (85 files)](EarthEnergy_Closure_v4.0_reproducibility.zip)
- [Independent computational and literature review](EarthEnergy_Closure_v4.0_REVIEW.md)
- [Fresh complete replay log](EarthEnergy_Closure_v4.0_full_replay.log)

Revision 4.0 replaces the earlier third-party CERES derivative with the directly obtained official NASA CERES EBAF-TOA Ed4.2.1 global monthly NetCDF3 subset. Two independent decoders agree exactly on 319 months and seven radiation fields; all 20 annual tent integrals are reconstructed with rational arithmetic at source precision. The full spatial granule was not retrieved. The NOAA/JMA inputs are rebuilt from prior native-source audit records.

A new shared monthly radiation and auxiliary-storage model includes deep ocean, land, atmosphere and cryosphere. For the complete 2005–2020 inventory window, the reported auxiliary heat storage increase is 36.514074934 ZJ, but its effect on the equal-scale, calibration-invariant compatibility budget is at most 1.098395 ZJ (rounded upward). Under stipulated B=0.2 W/m², G=0.01 W/m²/year, U=V=0, the matched joint NOAA/JMA budget changes from 11.871080 to 10.923564 ZJ. The constant-offset two-product floor is 6.9332665 ZJ. Separately, the 2005–2025 original continuous model at R=0.2 W/m² and G=0 has optimum 20.033931 ZJ; this is a different model/window, not a directly comparable reduction.

## Verification

160 continuous and 468 shared-inventory model certificates, 35 inverse brackets and 62 endpoint certificates pass independent rational verification; 42 moment-domain and 503 independently constructed latent-state LP optimizations agree with certified intervals. All six quotient influence calculations, 3,360 triple inequalities, five necessary flux-range bounds and 42 matched correction differences pass verification. A fresh replay from the privately archived ZIP after rebuilding the exact inputs from the pinned NASA subset and IGCC CSV completed every step of `python replay_v4.py` in the pinned Python environment. The earlier partial-replay limitation recorded in the archived review is historical: all regenerated numerical files matched the original manifest, and the five regenerated figure PDFs rendered pixel-identically (binary metadata differed). The fresh replay log is provided separately. See the archive README for source attribution, instructions and limitations.

These are conditional compatibility diagnostics, **not** measured instrument errors, hard physical uncertainty bounds, a newly discovered climate forcing mechanism or a falsification of conservation. Published CERES comparisons motivate the sensitivity scales but do not establish bounds relative to truth. The deep-ocean trajectory is prescribed, non-ocean observations are incomplete after 2020, and projected auxiliary storage is explicitly hypothetical. Joint covariance and raw GCOS component reconstruction are unavailable. No external peer review, journal acceptance or Lean formalization is claimed. The original NASA file remains private; the included IGCC data are CC BY 4.0 with attribution in the archive.

## Earlier releases

- [Revision 3.1 manuscript](EarthEnergy_Closure_v3.1_manuscript.pdf) · [archive](EarthEnergy_Closure_v3.1_reproducibility.zip) · [review](EarthEnergy_Closure_v3.1_REVIEW.md)
- [Revision 2 manuscript](EarthEnergy_Closure_v2_manuscript.pdf) · [archive](EarthEnergy_Closure_v2_reproducibility.zip)

## SHA-256 (revision 4.0)

```
44afd35938e9c5e351ea15e69a74ed8d263833435730bc5d93359ac842ede1b4  EarthEnergy_Closure_v4.0_manuscript.pdf
82682054f37c2406f519c1c0da524e835927dce0454764c9957f57aa0e439f2f  EarthEnergy_Closure_v4.0_reproducibility.zip
210e298cffed9c207a6a8b01dcdf6dc099c0a6e90fb4666f8efc2ba75c70512d  EarthEnergy_Closure_v4.0_REVIEW.md
4093b36f446790cc62577b3a3411f046ebf02e2f2ac7f5ddb7e1d533b57cd34a  EarthEnergy_Closure_v4.0_full_replay.log
```
