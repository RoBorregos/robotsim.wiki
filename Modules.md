# Modules
The simulator has two main modules to function: the map module and the robot module.
## Map
This module creates the virtual environment in which the robot will navigate. It's composed of a matrix of Tiles that can be customized to contain other characteristics of the environment.

## Robot
This module saves the state of the robot simulated, such as size, position, and orientation in reference to the map.

It also has some basic functions to change its state, such as:
* set_position: sets the position and orientation of the robot in the map
* move / rotate functions: makes the robot change its position and orientation state, as well as displaying the movement animation.