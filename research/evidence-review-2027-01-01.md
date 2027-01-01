# Repeated real-data benchmark spread

**Evidence review — 2027-01-01**

## Retained input

- Repository artifact: `web-react/public/results/benchmarks.json`
- Git blob SHA: `0501ed7075e38208430dab604f2e936464e02f1f`

This review uses the retained artifact at the revision identified above. Numerical comparisons are secondary calculations from the archived values, where applicable; no raw-observation reprocessing or fresh pipeline/test execution is claimed.

## Finding

2 real-data runs on 720000 entries: mean wall time 290.01 s, range 285.67–294.35 s; peak traced allocations range 205.74–205.74 MiB.

## Interpretation boundary

tracemalloc is not total RSS; two runs do not establish performance scaling.

## Next validation experiment

Repeat on isolated runs at multiple image sizes, measuring RSS and flux-recovery quality alongside runtime.

Record the input revision, analysis configuration, exclusions, and uncertainty definition alongside future results; retain the archived baseline for comparison.
