``Welcome to the retina wiki!

To make changes go to [ExecuteRetina.cpp](https://github.com/yandexdataschool/retina/blob/master/src/ExecuteRetina.cpp).

Grid is a framework to emulate multi dimensions.
As a parameter it takes set of dimension, each dimension represented by vector<double> boarder points in the grid.
Second parameter is a function that generates object from vector<double>vc where vc[0] from first dimension, vc[1] from second dimension and etc.

[`IOptimization`](https://github.com/yandexdataschool/retina/blob/master/src/optimizations/IOptimization.h) is a template interface that optimize `std::function<double(Arg)> function`. Example is [`GridOptimization`](https://github.com/yandexdataschool/retina/blob/master/src/optimizations/GridOptimization.h).

Algorithms consists from two parts
FindTracks defines function that finds track parameters from event. Two possible solution created for this retinaProjectionTrackRestore and retinaFullTrackRestore. Both of them are accepting pointer to `IOptimization*` as a way to find tracks parameters.

FindPoints is a function that for hits and track parameters, assign hits to tracks. Example is findHits function assign for each track 3 closest points from event.

`
auto findTracks = std::bind(retinaProjectionTrackRestore, <br>
  std::placeholders::_1, <br>
  optimization.get(), <br>
  retina_sharpness <br>
);
auto findPoints = std::bind(
  findHits, <br>
  std::placeholders::_1, 
  std::placeholders::_2
);
`

 
