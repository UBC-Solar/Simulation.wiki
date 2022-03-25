This page is to help you understand the file structure of the simulation.

## Simulation directory

When you enter the `Simulation` directory, you should see the following folders and files:

- [data](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#data)
- [docs](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#docs)
- [examples](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#examples)
- [simulation](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#simulation)
- [test](https://github.com/UBC-Solar/Simulation/wiki/Program-structure#test)

NOTE: these may not be all the folders you see in the directory, but these are the only ones that are important for you to know.

## data/

This folder contains the various files and information the simulation needs to run. Currently, the most important pieces of data are inside the `route` and `weather` sub-folders. 

These sub-folders contain `.npz` files (i.e., zipped NumPy arrays) which contain the route data (route coordinates, elevations at route coordinates, etc.) and weather data (wind direction and speed, cloud cover, etc.). These `.npz` files are read by the simulation when it is run.

The reason these files have been cached is for performance. Otherwise, the simulation would spend time collecting this data from external APIs (Google Maps API & OpenWeatherAPI) every time it was run. Since we want this to be fast, we instead call the APIs once, store the data, and then read from the stored files when we need the data.

## docs/

Contains some preliminary diagrams for our simulation structure.

## examples/

This folder contains Python files that use the classes written in `simulation/` to actually calculate a result by inputting speeds.

### `examples/max_distance_from_speed_using_arrays.py`

Here, we input a speed array and get back a predicted maximum traversable distance. We've also worked to add an optimization layer on top of it to kickstart our race strategy. This should be used to model and optimize FSGP. But, a distance model for ASC can also be calculated.

### `examples/fastest_time_given_distance.py`

Here, this file optimizes the speeds to complete a route in the shortest time possible. This should be used to model and optimize ASC and ASC only! The behaviour for FSGP is not really tested.

## simulation/

This folder contains implementations of all the simulation classes. A high-level picture of the structure of these classes can be found [here](https://github.com/UBC-Solar/Simulation/wiki/Class-structure#simulation-class-structure). Some more information about the function of these classes can be found [here](https://github.com/UBC-Solar/Simulation/wiki/Class-dictionary).

## test/

This folder contains all the tests we use to ensure the simulation is running correctly and as expected. As of now, all the tests are broken.

Because we are using pytest to automatically run our tests, the Python file you put your tests in must begin with `test_`. If you would like to write
tests for your code, look at some of the tests that have already been written for a start.
