This page collects some potential ideas.
These are more exploratory in nature and may or may not be fruitful and highly depend on implementation. 
Before you invest significant effort in these or before opening a PR, please reach out to a PyCalphad maintainer.

# Performance and Correctness

1. Grid sampling (specifically evaluating the energy and moles kernels) and starting point (lower convex hull) determination scale linearly with system size and number of points. We want the lowest number of high quality points here. Two ideas:
    1. ~~Reduce endmember pair grid point density independently of random Halton grid~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
    2. If the Gibbs energy of a phase can be provably convex (e.g. 1 sublattice ideal phases), reduce sampling to endmembers only and ensure one gets in the minimizer starting point since they are trivially optimized.
    3. ~~Reduce the number of points in the grid and do local energy minimization a few Newton-KKT single phase iterations for each composition set~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
2. Try lower precision floats in places where we're memory limited (energy and composition kernels, hot loop of `hyperplane`). Then we can use full precision for solver since that's where the answers matter.
3. Migrate to C++ core. The PyCalphad 0.13 core defines the core API with `PhaseRecord`, `global_equilibrium`, `local_equilibrium`, etc.. The core should be able to stand alone as a library so we can have a Python-free, C++ only library that can be integrated into other codes, like multiphysics codes. We can preserve the same general structure. `Database` objects -> `Model` objects that have symbolic energy functions and derivatives in `PhaseRecord` objects -> sample the constitution space -> evaluate energy and moles on fast, kernels -> compute starting point (construct `CompositionSet` objects of the stable and some selected metastable `CompositionSet` objects) -> Newton solver to modify in place and do global min checks against the grid. Preserve the test suite that contains many correctness/acceptance tests.
4. Lower memory usage in `calculate` to not repack per-phase points arrays into a dense array. This may require working around or removing xarray which assumes dense blocks of memory for point grids. 
5. For Python 3.15, investigate multithreading opportunities for parallelization at different levels of granularity. Some ideas: mapping across lines, Workspace across equilibria, calculate across phases (energy and moles kernel evaluation), minimizer across phases (filling and inverting phase matrices)
6. For `hyperplane`, on each iteration, attempt to prune points that can never be on the lower convex hull to make subsequent iterations iterate through many fewer points.
7. ~~Use buffer objects in the minimizer to store and pass around chunks of memory for the arrays~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
8. Cache or otherwise setup `filter_phases` to not re-filter in multiple places in the code. Maybe irrelevant for `Workspace` assuming good invalidation.
9. Refactor some tests to be less integration tests and split things up if they are explictly testing grid, starting point, or minimizer pathologies to have better unit tests. Maybe keep around integrated tests too so we can be sure there are no regressions. 
10. ~~Symbolically inverse phase matrices~~ this doesn't improve accuracy and the symbolic expressions blow up, so it's not worth it. The inversion isn’t a big part of the solver runtime anyway.
11. ~~Use Lindwall Al-Fe-O database as feature database for ionic liquid. Also use for DAT tests~~ done in [#800](https://github.com/pycalphad/pycalphad/pull/800)
12. ~~Support Jansson derivative factorization API that can do one shot-parameter gradients~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
13. ~~Allow symbols overrides to be a separate API input to PhaseRecord callables to keep derivatives small and useful per task (e.g. use only state variable derivatives during minimization and only parameter derivatives for Jansson calculations)~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
14. ~~tune `rcond` in LAPACK to better handle singular values. Might help give more reasonable results, but also be less strict?~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
15. Mapping fixes: 
    - ~~`ZPFState` line endings should have `REACHED_LIMIT`. `FAILED` when we find a metastable shouldn't happen (finding metastable should mean backtracking - this should not be a valid end state - we should always end at a global minimum stable end point and one of the types of ending geometries)~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
    - in `TielineStrategy` when the opposite-direction twin of a starting point can still map the other side of a line
    - duplicate lines: FCC_4SL and FCC_A1 labeling, Short overlaps under 0.25 steps. ternary duplicates
16. Should phase names be allowed to be abbreviated and then expanded? See binary collection CeO-08Dju for example
17. [[Inlining kernels for performance]]
18. Use one compiled function for G, grad, and Hessian. The minimizer calls them all back-to-back and benefit from CSE. A LLM-implemented prototype benchmark reported 20-46% faster than three separate calls. 
19. (TTFE) Stop repeating and don't compile stuff we don't use
20. ~~Hessians are symmetric and can be computed via mirroring the upper triangle. Halves the time to do the differentiation, much smaller gains on call time (due to simple expressions and CSE).~~ [#782](https://github.com/pycalphad/pycalphad/pull/782)
21. ~~Better re-use of the grid. The energies need to change usually only on changes in potentials (T, P). Compositions usually don't ever need to change as long as the chemical system and pdens stay the same. This is provable by checking which state variables the expressions depend on. One way to do this would be to add grid as a `TypedField` on `Workspace` and update the composition and energy grid as the `Workspace` conditions change. It's a bit clumsy because the `LightDataset` you get back from `calculate` does not make it very easy to update different parts of the dataset independently - we probably need a better mechanism for grid storage~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)

# Documentation
1. “How to update PyCalphad” as part of the install documentation
2. ~~Rework installation documentation to add `uv` as the main route.~~ done in [#759](https://github.com/pycalphad/pycalphad/pull/759)
3. Introductory tutorial that picks a specific system and does an end to end study showing the most relevant features. Could be split up over several notebooks and would become the basis for workshop material. 
    - Unary G-T `calculate`, then unary `G-T` equilibrium, enthalpy change
    - Background-aware tutorials: The Keras docs have two versions: one for ML researchers and one for engineers: [https://keras.io/getting_started/](https://keras.io/getting_started/). This is similar to the "false beginners" concept, but the keras docs take it a step further by having background-aware tutorials, which is really cool. pycalphad could use
		- tutorial for calphadians: sort of a quick-start and map of concepts from other softwares
		- tutorial for materials scientists without calphad background: balance of “where to get databases” and “understanding correctness/extrapolations/models” and “how to interpret results”
		- tutorial for ML/data scientists: lean more towards how to do lots of calculations quickly and export the results from xarray to something like Pandas, etc. for training
		- it could also be good to have ach of those getting started guides link out to other relevant concepts. Both materials scientist generalists and ML/data scientists probably care about mass exporting data (e.g. for some design or ML task). 
4. Example of how to parallelize PyCalphad over compositions. Threading preferred, dask/multiprocessing possible. tqdm / progress bars maybe.
5. Hot loop solver example where `CompositionSet` objects are constructed on the fly. ESPEI-like pattern. We could also use something like this to store chemical potentials and composition sets in Scheil to be more dynamic for on-the-fly re-evaluation (and greatly reduce storage)
6. CITATION.cff file
7. Document Why pycalphad?"
	- Tools for forward calculations: need to be able to do the calculations in automated, high-throughput fashion
		- materials design needs
		- High-throughput data generation for ML  
	- API supporting development of research software 
		- Build platforms for R&D on top: ESPEI (UQ), PDUQ (UP), PyPhaseField (PF), Kawin (KWN precipitation), Scheil
		- Through the common API, enable support interoperability 
	- Architecture designed to support scientific research
		- Develop new models (thermochemical and thermo physical properties)
		- platform to incorporate and innovate in numerical methods
	- Pedagogical: 
		- by being free (gratis) it is accessible to a broad research community
		- by being open, it can be inspected and understood
8. Pedagogical docs for the binary equilibrium route: G-X curves to grid to starting_point to solve (animated)
9. Documented table about covering things can be used with `Workspace.get`
10. "Tools using PyCalphad" docs - "officially" supported by PyCalphad maintainers vs. community tools

## Examples 
1. PCT curves
2. Ellingham diagrams 
3. Custom phase legend
4. Cleanup examples to be less of a "gallery" (e.g. a bunch of phase diagrams). Should be more focused on "one problem, one example", though variants that solve different problems are in scope still.
5. 3D ternary visualization for VR

# Features and API changes
1. Drop xarray as a required dependence. Possible we can make it optional. But it might be better to just not loop. 
2. Support adding solution points to an internal memory cache for warm grid/solve starts (similar to how `scheil` does it). Potential risk in that the code becomes non-idempotent and harder to debug because solves become path-history dependent. 
3. `Workspace`-level API support for fixed phase conditions
4. ~~Use sensitivity matrix for Jansson derivatives with respect to model parameters (as `Database.symbols` - which ESPEI gradients currently hacks in via defining all parameter symbols as `v.IndependentPotential` objects [see here](https://github.com/PhasesResearchLab/ESPEI/pull/268/changes#diff-a270a8522e453690164cabe8cf7eee84800146b529b1b89c36aa99d34a57063e))~~ done in [#805](https://github.com/pycalphad/pycalphad/pull/805)
5. ~~Mapping monovariant lines for liquidus projections~~ done in [#806](https://github.com/pycalphad/pycalphad/pull/806)
6. Better support for conditions like activity and reference states in conditions or enthalpy as condition
7. Formalize a `ModelProtocol` 
8. Ensure sampling across the disordered line for partitioned model phases
9. For 1.0, re-evaluate the names for `calculate`, etc. 
10. Paraequilibrium, orthoequilibrium, Scheil with fast-diffusers
11. [[EquilibriumResult API]] to make `CompositionSets` more first-class objects (replaces xarray from #1)

# Maintenance
1. Switch to a more modern build system like scikit-build-core or meson