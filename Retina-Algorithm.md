Welcome to the retina wiki!

To make changes go to [ExecuteRetina.cpp](https://github.com/yandexdataschool/retina/blob/master/src/ExecuteRetina.cpp).

Algorithms consists from two parts:

`FindTracks` defines function that finds track parameters from event. Two possible solution created for this retinaProjectionTrackRestore and retinaFullTrackRestore. Parameters of this functions is, event `EventInfo`, optimization algorithm `IOptimization*` and retina sharpness coefficient. 
`retinaProjectionTrackRestore` and `retinaFullTrackRestore` returns set of restored tracks `std::vector<TrackPure>.`  

`FindPoints` is a function that for hits and track parameters, assign hits to tracks. Example is `findHits` function that have `EventInfo` and `std::vector<TrackPure>` and returns sets of hits `std::vector<Track>` each contains 3 closest points from event.

[`Grid`](https://github.com/yandexdataschool/retina/blob/master/src/optimizations/Grid.h)
 is a framework to support multi dimensions objects.
As a parameter it takes set of dimension, each dimension represented by vector<double> boarder points in the grid.
Second parameter is a function that generates object from vector<double>vc where vc[0] from first dimension, vc[1] from second dimension and etc.

[`IOptimization`](https://github.com/yandexdataschool/retina/blob/master/src/optimizations/IOptimization.h) is a template interface that optimize `std::function<double(Arg)> function`. Example is [`GridOptimization`](https://github.com/yandexdataschool/retina/blob/master/src/optimizations/GridOptimization.h).

