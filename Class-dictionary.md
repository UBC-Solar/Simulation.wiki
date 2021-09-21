Below is a categorized list of all the classes being employed in the simulation currently and a little information about them. If you'd like to know more about the simulation classes, browse the simulation code. There is a ton of docstrings detailing the code. 

To see how all of the classes relate to each other, refer to [this](https://github.com/UBC-Solar/Simulation/wiki/Class-structure#simulation-class-structure).

NOTE: All of these classes can be found in `Simulation/simulation/`.

## Car Classes

### Abstract Base Classes

- **Producer:** represents a generic energy producer.
- **Consumer:** represents a generic energy consumer.
- **Storage:** represents a generic energy storer.

### Base Classes

- **BaseArray:** represents any solar array.
- **BaseRegen:** represents any regen system.
- **BaseMotor:** represents any electric motor.
- **BaseLVS:** represents any low-voltage system.
- **BaseBattery:** represents any battery pack.

### Concrete Classes

- **BasicArray:** represents the DayBreak solar car array modules.
- **BasicRegen:** represents the DayBreak solar car regen system.
- **BasicMotor:** represents the DayBreak solar car motor (NGM SC-150) and motor controller.
- **BasicLVS:** represents the DayBreak solar car low-voltage system.
- **BasicBattery:** represents the DayBreak solar car battery pack.

## Environment Classes

- **GIS (geographical information system):** this class gathers route data for us and helps us perform calculations on it. It also helps us keep track of the physical location of the car.
- **WeatherForecast:** this class gathers weather data and mainly helps us determine the weather experienced by the car (e.g., cloud cover, wind speeds) at a given location and time.
- **SolarCalculations:** this class keeps track of the location of the sun for us and therefore models the change in available solar energy over the course of a day.

## Simulation Classes

- **MainSimulation:** this is where all the simulation calculations take place. All the _environment classes_ and _concrete classes_ listed previously are all contained and used inside this class. 

- **SimulationResult:** this is a class to store key pieces of data between the initial run and optimization run. Currently, this data consists of the following:
  - `speed_kmh`: an input speed array (km/h)
  - `distances`: an array of cumulative distances defined by `speed_kmh` (km)
  - `state_of_charge`: an array with values indicating the battery's percentage charge at every timestep
  - `solar_irradiances`: an array of solar irradiance values (Global Horizontal Irradiance in W/m^2)
  - `wind_speeds`: an array of wind speeds in the direction opposite to the bearing of the vehicle (m/s)
  - `gis_route_elevations_at_each_tick`: an array of elevations the car travels on (m)
  - `cloud_covers`: Currently not in use. See [this issue](https://github.com/UBC-Solar/Simulation/issues/61) for a proposed model for cloud cover.