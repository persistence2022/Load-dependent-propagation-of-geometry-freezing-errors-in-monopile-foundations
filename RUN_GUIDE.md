# Numerical reproduction

The primary entry is `run_supplement.m`. It resolves dependencies relative to its own location and restores the previous MATLAB path and working directory when execution ends. Use a writable working copy. Mechanical force and length units are N and m unless a column name specifies a display conversion. Input and reference arrays retain their stored precision. The plotting functions share `research_base/research/code/publication_figure.m` for panel layout, line styles, markers, legends and typography.

## Environment

The code targets MATLAB R2024b and has been executed in MATLAB 24.2.0.2712019, Windows PCWIN64. The main mechanical, prediction and plotting paths use Base MATLAB and its Java virtual machine. PDF, SVG and native FIG export use MATLAB. EMF export is a Windows graphics operation. Other operating systems require a supported export substitute for EMF.

Optional Python implementation comparisons use SciPy and OpenPile. The recorded dependency set is `research_base/research/pisa_model/requirements_reference.txt`. The primary MATLAB analyses do not import these Python packages. Their separate installation and comparison commands are described in DEPENDENCIES.md.

## Commands

| Command | Work performed | Output |
|---|---|---|
| `run_supplement('checks')` | Verifies ten auxiliary input files and eleven mechanical sources, resolves four result pointers, checks 120 applicability records and solves two prescribed displacement states | `reproduction_runs/checks_*` and `research_base/research/QA/entrypoint_checks_*` |
| `run_supplement('smoke')` | Executes small PISA design, traditional clay and sand baseline, and field model/specimen flows | New `design_smoke_*` or `smoke_*` folders under the corresponding results/runs directories |
| `run_supplement('audit')` | Refits and recalibrates predictors, repeats group bootstrap calculations and all 120 policy runs, and performs 25 consistency and information-isolation checks | New `research_base/auxiliary_evaluation/runs/audit_*` |
| `run_supplement('finite_update')` | Solves the four diameter combinations, integrates each reaction term, compares the two update orders, refines the integration and mesh, and calculates nominal equilibrium shares | `reproduction_runs/finite_update_*` with five scientific CSV tables, a `dense` subfolder and Figures 19 and S19 |
| `run_supplement('figures')` | Regenerates quantitative figures from full-precision numerical reference results | `research_base/research/figures`, `research_base/mesh_verification/figures`, `research_base/auxiliary_evaluation/plotting/*/figures` and `reproduction_runs/figures_*` |
| `run_supplement('formal')` | Recalculates the main mechanical design, geometry mechanism, conventional baseline and field-comparison analyses and their figures | New main-model result folders and updated local current-result pointers |
| `run_supplement('generate_auxiliary')` | Generates the 260 development/calibration/test geometries and 128 candidate geometries, solves paired loads, refits predictors and reruns the policies | `auxiliary_generation/runs/generated_*` and newly generated solver cache entries |

FIGURE_MAP.csv links the 35 output stems to the figure numbers in the article and supplement, panel counts, plotting functions and data files. The 35 quantitative figure sets use the numerical results distributed with the article. The two diameter-path figures can be solved directly with the finite diameter command. The formal command reruns the design, derivative, conventional baseline and field studies and points the local figure routines to those calculated outputs. Run the figures command in a fresh copy to plot the supplied reference values. The finite diameter command explicitly reads the nominal reference ordinates and slopes under the numerical reference directory. It computes new equilibrium solutions before comparing them with these quantities.

The audit applies the recorded development cost ratio to the original response arrays. The independent unit is a geometry. The paired bootstrap uses 500 resamples of all 120 test geometries with seed 271828. The archived prediction structure and the input configuration must agree on this seed. Auxiliary regeneration measures new costs. Changes in wall time can consequently change policy paths even when the mechanical responses agree.

## Data and paths

`research_base/research/pisa_model` contains the PISA reaction laws, beam interpolation, assembly, nonlinear solver and module checks. `research_base/research/code` contains the design comparison, geometric partial and total derivatives, adjoint channels and plotting routines. Traditional and field analyses occupy `design_baselines` and `field_validation`.

The four `current_*.json` result pointers use local relative paths. Their target directories contain full-precision reference results. Files under `sources/design_benchmarks`, `published_data` and `soil_profiles` contain numerical-curve extraction and interpreted-profile data. The soil-profile directory retains the vector-coordinate and physical-unit data used for extraction.

`research_base/auxiliary_evaluation/inputs/formal` contains the ten inputs listed in `input_manifest.csv`. The auxiliary source code operates on one row per geometry after the maximum over two prescribed load cases is taken. The 80 development, 60 calibration and 120 test geometries remain grouped. The separate finite candidate pool contains 128 geometries.

Full-precision response arrays are supplied as reference results. Auxiliary generation creates solver outputs and cache keys from the mechanical sources, configuration, geometry, treatment and loads. Cache reuse across MATLAB releases requires a separate numerical equivalence check.

## Targeted numerical checks

The source files `run_pisa_validation.m`, `run_pisa_crosschecks.m`, `run_cowden_profile_verification.m`, `compare_openpile_curves.m`, `verify_design_baselines.m`, `verify_field_numerics.m` and `run_targeted_mesh_review.m` provide focused checks. Add their containing directories to the MATLAB path and inspect their function signatures before use. They write fresh output in their stated local result directories.

The primary nonlinear residual tolerance is 1e-9. Neither 80-element branch for Clay D1 at the reference load met this criterion. The table `failed_cases.csv` gives the load-step index and relative residual at the reported precision for both branches. The 80-element Clay D1 diagnostic uses 3e-9. Separate mesh checks for the conventional design models and the field comparisons use 1e-8 and 3e-9, respectively. Graphical reading envelopes, numerical mesh differences and physical comparison errors have distinct interpretations.

The main PISA derivatives assume fixed wall thickness, embedded length, load height and external load. Soil-law geometry is changed separately from actual beam geometry. The finite diameter comparison uses full nonlinear re-equilibration. Local adjoint sensitivity is evaluated at the nominal state. Calibration-domain and displacement-domain flags remain part of the result tables.

Reference MAT files retain the computed arrays and model parameters. Stored anonymous callbacks are represented by their mathematical expressions and captured parameters without local executable bindings. Executable callbacks are constructed by the supplied configuration functions during a new calculation.

## Finite diameter and matched-state calculations

The unified entry sets the MATLAB search path. The plots and endpoint checks use `research_base/research/reference_results/finite_update`. The finite_update command regenerates those five CSV files in a separate output folder. It does not alter the input tables. Results depend on the PISA constitutive functions, the prescribed design conditions, the interpreted clay profile and the published three-dimensional force ordinates. Case identifiers Clay_D1, Clay_D2, Sand_D2t_Dr55 and Sand_D2t_Dr85 correspond to Clay D1, Clay D2, Sand 55 and Sand 85.

- `finite_update.csv` contains the four displacement states, the two reductions relative to the nominal displacement, bias relative to updated displacement, both soil shares of the reduction, the nominal linear estimate and four signed integrated contributions. The difference between the percentages for the two update orders is in percentage points. All displacement fields use metres. The three domain columns refer to the original state, all sampled fixed-beam states and the state obtained by updating only the soil laws.
- `diameter_path.csv` records the normalised position from zero to one, soil diameter, solved ground displacement, the four signed derivatives at each of the two difference steps, and relative residuals. Beam diameter equals 1.10 times nominal. Each state uses 40 load levels including zero. Geometry partials use the same converged degrees of freedom in both perturbations.
- `integration_levels.csv` contains 4, 8 and 16 equal subintervals for each of the 12 comparisons. The first refinement value is undefined at the coarsest level. Simpson weights act on the local signed derivatives. Multiply by the negative diameter increment. The sum approximates the frozen displacement minus the updated displacement. Relative criteria are 0.001 for closure and refinement and 0.0005 for step halving. The channel fractions in Figure 19 use the sum of the four integrals.
- `refinement_checks.csv` separates 64-interval integration on the 40-element beam from the 80-element endpoint calculation. A mesh comparison uses one tolerance for all four states in each condition. The reference-load Clay D1 diagnostic uses a tolerance of 3e-9. The `dense` output stores the finer integration path and levels.
- `matched_channels.csv` compares the signed moment and force fractions with the soil contribution to displacement sensitivity by channel, using the same nominal force-controlled equilibria. Moment fractions include the lever arms for the distributed force and toe shear. All shares are percentages. The states within a condition are related calculations.

The source files for the two editable PowerPoint diagrams with data insets accompany the corresponding artwork. To recover the numerical inputs from the full article package, execute `python extract_plot_data.py` in the Figure 1 sources and `python extract_graphical_abstract_data.py` in the graphical abstract sources. Both scripts use the Python standard library. The PowerPoint slides contain the editable shapes and equations. The numerical entry does not require PowerPoint.

## Interpretation of fields and units

The optional boundary-value comparison uses SciPy 1.17.1. The pointwise comparison uses OpenPile 1.0.2. These two external implementations provide distinct mathematical comparisons. Input dimensions, fitting partitions and the scope of the numerical versus field evidence are listed in DATA_SOURCES.csv. The auxiliary split uses prescribed seeds 41021, 41022 and 41024. The finite candidate pool uses 53001. The grouped response arrays preserve the association between two loads on each geometry. A fixed development cost ratio is used for policy comparisons. A run made with new timing measurements can give different costs.

The column label `global_p95` identifies the global correction. This is the arithmetic mean of the reference response minus the fitted low-fidelity prediction, with equal weight for each development geometry. The labels `LowOnly`, `ReferenceOnly` and `DecisionAdaptive` correspond to Low, Reference and Adaptive in the figures. The query table records budget charges in query order for each strategy and starting set. The reported fitting costs enter the separate total-cost calculation.
