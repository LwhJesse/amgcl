# solver_cuda PR-scale benchmark

Labels:

- `baseline`: current upstream/master build
- `proposed`: this PR build

Source:

- raw runs: `summaries/pr-scale-solver/rawruns/`
- nsys summaries: `summaries/pr-scale-solver/nsys/`
- nsys reports: `profiles/pr-scale-solver/`
- csv: `plots/pr-scale-solver/pr_scale_solver.csv`

Raw timing points use median with p25-p75 error bars.
The x-axis uses unknowns, which equals matrix rows for this generated linear system.

| n | unknowns | nnz |
| ---: | ---: | ---: |
| 128 | 2097152 | 14581760 |
| 144 | 2985984 | 20777472 |
| 160 | 4096000 | 28518400 |
| 176 | 5451776 | 37976576 |
| 184 | 6229504 | 43403392 |
| 192 | 7077888 | 49324032 |
| 200 | 8000000 | 55760000 |
| 208 | 8998912 | 62732800 |
| 216 | 10077696 | 70263936 |
| 224 | 11239424 | 78374912 |
