Welcome to the retina wiki!

To make changes go to ExecuteRetina.cpp.

Grid is a framework to emulate multi dimensions.
As a parameter it takes set of dimension, each dimension represented by vector<double> boarder points in the grid.
Second parameter is a function that generates object from vector<double>vc where vc[0] from first dimension, vc[1] from second dimension and etc.

IOptimization<Arg> is in interface that optimize function Arg -> double. Example is GridOptimization.

Algorithms consists from two parts

FindTracks defines function that finds track parameters from event is. Two possible solution created for this retinaProjectionTrackRestore and retinaFullTrackRestore. Both of them are accepting IOptimization as a way to find tracks parameters.

FindPoints is a function that for hits and track parameters, assign hits to tracks. Example is findHits function assign for each track 3 closest points from event.



 

