## Movement

Each dynamic entity inherits their state and generic behaviour (including Movement) from the Entity class. In this class there are a number of movement functions that allow the Entity to traverse the World Stage.

There are a number of primary kinematic functions that can be called to fulfil a variety of tasks:

### move_forward(distance)

This function simply moves the entity forward by a distance in the direction it is currently facing.

### turn(direction)

This function turns the entity at right angles (90 degrees or pi/2 radians) either left or right depending on what is direction is passed.

### rotate_relative(angle)

This function rotates the entity a certain angle from the entity's current angular displacement.

### face_direction(cardinal_direction)

This function turns the entity to face one of the cardinal directions (North, East, West, or South).

### goto_xy(coordx, coordy) & goto_yx(coordx, coordy)

This function makes the entity traverse to a specified coordinate by calling the turn and face_direction functions above. The difference is goto_xy moves horizontally first and then vertically, and vice-versa for goto_yx.

![Goto functions](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/goto.png?raw=true)

## Technical information:

The move_forward() function simply increases the linear velocity of the robot until the distance is reached, while all the rotate/turning functions simply increase the angular velocity in the direction of the target angular displacement and decrease it incrementally as the entity's current angular displacement approaches the target. These functions also call a correct_theta() function which affords optimal error detection and correction for the robot state to align with the cardinal directions.

![Correct Theta function (self-correction)](https://github.com/Ofekw/SoftEng-306-Project-1/blob/master/resources/correct_theta.png?raw=true)



