Here is step-by-step explanation of retina algorithm properties

First of all dimension that will be used in grid. `generateUniformDimension(min, max, resolution)` creates uniformed vector of `resolution` number of points from `min` to `max`.
`
  const std::vector<std::vector<double> > dim = {
    generateUniformDimension(-1, 1, 1000),
    generateUniformDimension(-0.3, 0.3, 1000)
  };
`
Grid generate N dimensional space of every possible combination of point from first dimension, and point from second dimension, and point from third dimension and etc. In this case there is only two dimensions.
`Grid<Arg> grid(dim, generator);`
generator is a function that generate object of type `Arg` from point in N dimensional space. 
For example `trackProjectionGenerator` generate `TrackProjection` using first dimension as `x0`, second dimension as `y0`.

`GridOptimization<Arg>(grid)` - is instance of IOptimization that takes grid of `Arg` as a space where to search for local maximums. 

As a function to find tracks `std::bind(retinaProjectionTrackRestore, std::placeholders::_1, optimization.get(), 1e3)` used first parameter is `EventInfo&`, second parameter is instance of IOptimization to find local maximums, third is retina sharpness coefficient.
