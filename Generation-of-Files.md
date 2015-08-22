##World File
The world file is done by the "generateWorld" script. It creates the boundary and generates the rows of orchards which is configurable.

##Entity Generation
Generation of the entity files are done by the "generateEntity" script which generates script for each type of robot and the number for each type is determined in the config file. The generation is done by using a template file for each entity type and changing the constructor to have the correct inputs like id number and initial x and y values. 
The "generateEntity" script also writes to the world file to include the robot models and their initial positions.

##Obstacle Generation
Two types of obstacles are generated at random positions between the orchard rows. The number generated are also based on the config file. This is done by the "generateObstacle" script which writes to the world file. 