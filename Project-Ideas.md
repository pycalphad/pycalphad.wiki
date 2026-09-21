# Performance

1. Grid sampling (specifically evaluating the energy and moles kernels) and starting point (lower convex hull) determination scale linearly with system size and number of points. We want the lowest number of high quality points here. Two ideas:
    1. For cases where endmembers are << internal DOF, Halton sample in endmember space rather than DOF space
    2. Reduce endmember pair grid point density independently of random Halton grid