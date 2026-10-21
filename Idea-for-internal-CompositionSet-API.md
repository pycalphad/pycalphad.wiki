With the property framework, to fully reproduce any property we need to have:

1. All stable `CompositionSet` objects (their site fractions and phase amount)
2. chemical potentials
3. the equilibrium conditions used to find the above

Mapping already does this, e.g.

```python
class Point():
    global_conditions : dict[v.StateVariable, float]
    chemical_potentials : [float]
    _fixed_composition_sets : [CompositionSet]
    _free_composition_sets : [CompositionSet]

    get_property()
    get_local_property()
```

the idea here is to generalize and stabilize this so that it can be used globally by PyCalphad and downstream packages that need to store and serialize the results from equilibria for later use like Scheil or ESPEI when doing UQ, LLNL's Materials Acceleration Platform.

If possible, I'd like to use a structure of arrays kind of pattern, that we can pack densely, but that might be more a performance optimization than how a user would store/serialize.

Maybe `EquilibriumResult` as name?

