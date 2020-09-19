Below is a categorized list of all the classes being employed in the simulation currently and a little information about them. If you'd like to know more about the simulation classes, browse the simulation code. There is a ton of docstrings detailing the code. 

To see how all of the classes relate to each other, refer to [this](https://github.com/UBC-Solar/Simulation/wiki/Class-structure#simulation-class-structure).

NOTE: All of these classes can be found in `Simulation/simulation/`.

## Car classes

### Abstract base classes

- **Producer:** represents a generic energy producer.
- **Consumer:** represents a generic energy consumer.
- **Storage:** represents a generic energy storer.

### Base classes

- **BaseArray:** represents any solar array.
- **BaseRegen:** represents any regen system.
- **BaseMotor:** represents any electric motor.
- **BaseLVS:** represents any low-voltage system.
- **BaseBattery:** represents any battery pack.

### Concrete classes

- **BasicArray:** represents the DayBreak solar car array modules.
- **BasicRegen:** represents the DayBreak solar car regen system.
- **BasicMotor:** represents the DayBreak solar car motor (NGM SC-150) and motor controller.
- **BasicLVS:** represents the DayBreak solar car low-voltage system.
- **BasicBattery:** represents the DayBreak solar car battery pack.

## Environment classes

- **GIS (geographical information system):** this class gathers route data for us and helps us perform calculations on it. It also helps us keep track of the physical location of the car.
- **WeatherForecast:** this class gathers weather data and mainly helps us determine the weather experienced by the car (e.g., cloud cover, wind speeds) at a given location and time.
- **SolarCalculations:** this class keeps track of the location of the sun for us and therefore models the change in available solar energy over the course of a day.

## Simulation classes

- **Simulation:** this is where all the simulation calculations take place. All the _environment classes_ and _concrete classes_ listed previously are all contained and used inside this class. 