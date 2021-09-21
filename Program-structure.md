
This page is to help you understand the file structure of the simulation.

## Simulation directory

When you enter the `Simulation` directory, you should see the following folders and files:

- [data](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#data)
- [docs](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#docs)
- [examples](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#examples)
- [optimization](https://github.com/UBC-Solar/Simulation/tree/Program-structure#optimization)
- [scripts](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#scripts)
- [simulation](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#simulation)
- [test](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#test)

NOTE: these may not be all the folders you see in the directory, but these are the only ones that are important for you to know.

## data/

This folder contains the various files and information the simulation needs to run. Currently, the most important pieces of data are inside the `route` and `weather` sub-folders. 

These sub-folders contain .npz files (i.e., zipped NumPy arrays) which contain the route data (route coordinates, elevations at route coordinates, etc.) and weather data (wind direction and speed, cloud cover, etc.). These .npz files are read by the simulation when it is run.

The reason these files have been cached is for performance. Otherwise, the simulation would spend a few minutes collecting this data from external APIs (the Google Maps API & OpenWeatherAPI) every time it was run. Since this slow-down is undesirable, we instead call the APIs once, store the data, and then read from the stored files when we need the data.

## docs/

Contains some preliminary diagrams for our simulation structure.

## examples/

This folder contains Python files that use the classes written in `simulation/` to actually calculate a result. Currently, we are mainly working on the `max_distance_from_speed_using_arrays.py` fil.

It is in that file that we send inputs into the `Simulation` class and receive results. More specifically, we input a speed array and get back a predicted maximum traversable distance. We've also worked to add an optimization layer on top of it to kickstart our race strategy.

## optimization/

The optimization folder contains [this file](https://github.com/UBC-Solar/Simulation/blob/master/optimization/optimisation_method_testing.py) that was used for testing a series of optimization algorithms. We ended up using this [Bayesian Optimization](https://github.com/fmfn/BayesianOptimization)n library.

## scripts/

Supposed to contain scripts that automate various tasks for us. Have not really needed that yet though.

## simulation/

This folder contains implementations of all the simulation classes. A high-level picture of the structure of these classes can be found [here](https://github.com/UBC-Solar/Simulation/wiki/Class-structure#simulation-class-structure). Some more information about the function of these classes can be found [here](https://github.com/UBC-Solar/Simulation/wiki/Class-dictionary).

## test/

This folder contains all the tests we use to ensure the simulation is running correctly and as expected. As of now, all the tests are broken.

Because we are using pytest to automatically run our tests, the Python file you put your tests in must begin with `test_`. If you would like to write
tests for your code, look at some of the tests that have already been written for a start.

Note: The simulation code has changed a lot in the past year and our test suite has not kept up well. This is something I hope to address sometime down the line.
