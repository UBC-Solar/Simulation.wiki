# Simulation class structure

This page gives an overview of how the simulation's classes are structured.

## Overview

The simulation's classes can be broadly divided into two groups: _car classes_ and _environment classes_. 

- The car classes encompass all the classes that model components inside the car (e.g., battery, solar arrays). 
- The environment classes encompass all the classes that model external factors that affect the car (e.g., location, weather, the Sun)

The image below shows a high-level view of the simulation's class structure. (NOTE: This will be converted to a UML diagram soon).

> [[images/class_structure_resized.png]]

## Car classes

The car classes can be divided into three groups which are shown in the image above.

- The blue rectangle contains the simulation's _abstract classes_. These are never called explicitly but rather are inherited from.

- The green rectangle contains the simulation's _base classes_. These classes represent general forms of the component they are modeling. For example, the `BaseBattery` class represents **any** possible battery rather than a specific battery. This same concept can be applied to the rest of the base classes.

- The yellow rectangle contains the simulation's _concrete classes_. These classes implement the predicted behavior of the components within UBC Solar's DayBreak solar car. For example, the `BasicBattery` class models the actual battery within the DayBreak solar car.
 

With this being said, perhaps the reason for including _base classes_ within the simulation structure becomes clear. Essentially, the base classes allow us to switch out different components fairly easily. Imagine you wanted to simulate a new solar car that had a different battery pack with different characteristics than `BasicBattery`. All you would have to do is write a new class named `NewBattery` that inherits from the `BaseBattery` class (because `BaseBattery` models **any** battery). Since most of the generic behavior of a battery is already implemented by `BaseBattery`, you can focus on programming the specific behavior of your new battery pack.

## Environment classes

- The red rectangle in the image contains the simulation's _environment classes_. These classes represent external factors that affect the functioning of the car. Currently, these include the `GIS` (geographic information system), `WeatherForecast`, and `SolarCalculations` classes.

*** 

## Putting it all together

These car classes and environment classes brought together within the main `Simulation` class where calculations are performed on NumPy arrays to give a final simulation result. (NOTE: In the future, an optimization layer will be added on top of this.)

The image below shows a high-level view of how the core simulation algorithm works (yes I know it's kinda crappy but I made it in 2 minutes in microsoft paint).

> [[images/simulation_algorithm.png]]
