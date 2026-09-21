This page collects some potential ideas.
These are more exploratory in nature and may or may not be fruitful and highly depend on implementation. 
Before you invest significant effort in these or before opening a PR, please reach out to a PyCalphad maintainer.

# Performance

1. Grid sampling (specifically evaluating the energy and moles kernels) and starting point (lower convex hull) determination scale linearly with system size and number of points. We want the lowest number of high quality points here. Two ideas:
    1. For cases where number of endmembers are much less than number of internal DOF, Halton sample in endmember space rather than DOF space
    2. Reduce endmember pair grid point density independently of random Halton grid
    3. If the Gibbs energy of a phase can be provably convex (e.g. 1 sublattice ideal phases), reduce sampling to endmembers only and ensure one gets in the minimizer starting point since they are trivially optimized.
2. Try lower precision floats in places where we're memory limited (energy and composition kernels, hot loop of `hyperplane`). Then we can use full precision for solver since that's where the answers matter.
3. Migrate to C++ core. Needs a lot of thought about where the bindings boundary is to the Python bindings.
4. Lower memory usage in `calculate` to not repack per-phase points arrays into a dense array. This may require working around or removing xarray which assumes dense blocks of memory for point grids. 
5. For Python 3.15, investigate multithreading opportunities for parallelization at different levels of granularity. Some ideas: mapping across lines, Workspace across equilibria, calculate across phases (energy and moles kernel evaluation), minimizer across phases (filling and inverting phase matrices)
6. For `hyperplane`, on each iteration, attempt to prune points that can never be on the lower convex hull to make subsequent iterations iterate through many fewer points.


# Documentation
1. “How to update PyCalphad” as part of the install documentation
2. Rework installation documentation to add `uv` as the main route.
3. Introductory tutorial that picks a specific system and does an end to end study showing the most relevant features. Could be split up over several notebooks and would become the basis for workshop material.
4. Example of how to parallelize PyCalphad over compositions. Threading preferred, dask/multiprocessing possible. tqdm / progress bars maybe.
5. Hot loop solver example where `CompositionSet` objects are constructed on the fly. ESPEI-like pattern. We could also use something like this to store chemical potentials and composition sets in Scheil to be more dynamic for on-the-fly re-evaluation (and greatly reduce storage)
6. CITATION.cff file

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
4. Use adjoint method for Jansson derivatives with respect to model parameters (as `Database.symbols` - which ESPEI gradients currently hacks in via defining all parameter symbols as `v.IndependentPotential` objects [see here](https://github.com/PhasesResearchLab/ESPEI/pull/268/changes#diff-a270a8522e453690164cabe8cf7eee84800146b529b1b89c36aa99d34a57063e))
5. Mapping monovariant lines for liquidus projections
