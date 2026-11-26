# Primary-agent independent review — revision 3.1

2026-11-26. Release decision: suitable for public dissemination as a conditional, unreviewed mathematical/data-methods preprint. Not a discovery of an EEI physical mechanism, nor a guarantee of journal acceptance. Human authorship and submission responsibility remain pending.

## Additional independent checks

The original v3 archive was recovered from the private Drive and all 55 entries inspected; the internal checksum manifest passed. The standalone PDF and archived PDF were byte-identical. The proof was checked directly: integration by parts produces the annual tent; fixed-mass density bounds follow by comparing with endpoint indicators; the convex-domain converse constructs the same shared measurable residual; the dual follows from separation of the closed subspace-plus-compact set; inverse inequalities follow from the dual. The calendar weighting and drift were checked against direct polynomial integration. The existing solver-independent rational verifier was rerun: 160 observed certificates (maximum gap 1.940627623972385e-7 in their model-specific budget units), 15 inverse brackets, 27 endpoint certificates, 6,561 discrete synthetic functions and 2,299 constructive witnesses passed. The pinned 319-row CERES derivative and original Hakuba workbook were hash-checked and reprocessed; all 20 tent integrals and 15 annual records agreed. The JMA and NOAA comparisons in this run use the archived direct-source rebuild records, not a new download of their full original archives. The original NASA netCDF is still not independently decoded.

The new independent program `prime_independent_moment.py` implements the exact finite-dimensional convex moment domain, without importing the existing LP solver or kernel builder. The 42 numerical optimizations (24 joint configurations, 18 individual configurations including the matched-period geodetic and hydrographic cases) all succeeded. Maximum distance from the exact certified intervals: 4.658353702780005e-10. Maximum constraint violation: 9.714738188440843e-11. The code, full results and run log accompany the paper. This second optimizer is not an exact proof; the rational verification remains authoritative.

For R=0.2 W/m^2 and G=0, NOAA alone yields the same 20.036084 ZJ optimum as the joint model. The substantial dual weights occur in NOAA 2009, 2015 and 2024. The joint result therefore cannot be interpreted as corroboration from an independent JMA measurement. The two-product constant-offset floor, 6.933275 ZJ, is a different diagnostic, using the product-difference extrema in 2005 and 2007. It remains conditional on the common-target and constant-offset assumptions.

## Additional prior-art review

Searched public scholarly/web indexes for combinations of Earth energy imbalance, ocean heat content, annual averaging/triangular integration, bounded error, minimax, calibration, residual closure, optimization and lift zonoids. Reviewed relevant sources, including:

- Hakuba et al. (2024), DOI 10.1007/s10712-024-09849-5: 21-product intercomparison and data/coverage differences. These phenomena are not original to our work.
- L'Ecuyer et al. (2015), DOI 10.1175/JCLI-D-14-00556.1: observational energy and water-cycle closure by variational adjustment. Constrained closure optimization is established.
- Hakuba et al. (2021), DOI 10.1029/2021GL093624: geodetic estimation and comparison with hydrography; the distinct observational approach predates this study.
- Allan & Merchant (2025), DOI 10.1088/1748-9326/adb448: physical explanation of increasing imbalance using absorbed sunlight/cloud effects. Added to the paper to distinguish actual attribution from the present mathematical diagnostic.
- Joint inversion (2026), DOI 10.5194/essd-18-6945-2026: combining GRACE, altimetry and Argo; explicitly discusses ocean anchoring of CERES EBAF.
- Koshevoy & Mosler (1998), DOI 10.2307/3318721: lift-zonoid formulation of bounded-density moment geometry. The mathematics is not claimed as a new general theorem.
- NASA CERES Ed4.2.1 official product description (https://ceres.larc.nasa.gov/Data/): TOA net flux is constrained to ocean heat storage. Absolute calibration is not an independent replication.

No identical full annual-level formulation combining shared overlapping-tent moment constraints, offset-invariant dual certificates and certified inverse residual-range budgets was identified among the sources inspected. This is a targeted novelty review, not exhaustive priority clearance. It cannot exclude unindexed or unpublished work. The application-specific quantitative method is the defensible contribution.

## Remaining limitations

No independent physical justification of R/G, no full heat-inventory validation, no covariance model, no original NASA granule extraction, no Lean proof, and no external human peer review. Previous negative predictive results remain archived. Original data inputs are not redistributed. No new physical law or climate forcing is claimed. A physical-attribution paper would need stronger and distinct empirical evidence. No new hardware, paid compute, or Codex used.
